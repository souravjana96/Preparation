# NestJS Request Lifecycle

This is one of the most asked NestJS topics in interviews.

## Topics

1. [The Full Order](#1-the-full-order)
2. [Middleware](#2-middleware)
3. [Guards](#3-guards)
4. [Interceptors](#4-interceptors)
5. [Pipes](#5-pipes)
6. [Exception Filters](#6-exception-filters)
7. [Which One to Use](#7-which-one-to-use)
8. [Route, Controller and Global Level](#8-route-controller-and-global-level)
9. [Full Example: See the Order](#9-full-example-see-the-order)
10. [Interview Questions](#10-interview-questions)

---

## 1. The Full Order

```
Request
  ↓
1. Middleware            → runs first (logging, request id)
  ↓
2. Guards                → are you allowed?
  ↓
3. Interceptors (before) → start a timer
  ↓
4. Pipes                 → is the data valid?
  ↓
5. Controller → Service  → do the work
  ↓
6. Interceptors (after)  → change the response
  ↓
Response

Error thrown on the way  → Exception Filter → Response
```

**Easy way to remember:** **M**y **G**randma **I**s **P**reparing **C**hicken **I**ndoors
(Middleware, Guards, Interceptors, Pipes, Controller, Interceptors)

**Think of an airport:**

| Step | At the airport |
|---|---|
| Middleware | The entrance, everyone passes |
| Guard | Passport check |
| Interceptor | Staff who help before and after the flight |
| Pipe | Baggage check |
| Controller | The flight |
| Exception filter | The help desk when something goes wrong |

[⬆ Topics](#topics)

---

## 2. Middleware

**What:** runs before everything else. It is the same as Express middleware.

**Use it for:** logging, request ids, cookies, raw request work.

```ts
@Injectable()
export class RequestIdMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction): void {
    res.setHeader('x-request-id', randomUUID());
    next(); // go to the next step
  }
}

@Module({})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer.apply(RequestIdMiddleware).forRoutes(OrderController);
  }
}
```

**Remember:**
- If you forget `next()`, the request hangs.
- Middleware does not know which controller method will run. So it cannot read `@Roles()`. A guard can.

[⬆ Topics](#topics)

---

## 3. Guards

**What:** answers one question: **can this request continue?** It returns `true` or `false`.

**Use it for:** login checks, roles, permissions.

```ts
@Injectable()
export class JwtGuard implements CanActivate {
  constructor(private readonly jwtService: JwtService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const token = request.headers.authorization?.replace('Bearer ', '');

    if (!token) throw new UnauthorizedException('Please log in');

    try {
      request.user = await this.jwtService.verifyAsync(token);
      return true;
    } catch {
      throw new UnauthorizedException('Invalid token');
    }
  }
}

@Controller('orders')
@UseGuards(JwtGuard)
export class OrderController {
  @Get()
  findAll() {
    return [];
  }
}
```

| Status | Meaning | When |
|---|---|---|
| `401` | Who are you? | Not logged in, or a bad token |
| `403` | You are not allowed | Logged in, but wrong role |

If a guard returns `false`, NestJS sends `403`. For `401`, throw `UnauthorizedException` yourself.

**Authentication** checks who you are. **Authorization** checks what you can do.

[⬆ Topics](#topics)

---

## 4. Interceptors

**What:** runs code **before and after** the controller. It wraps around it.

**Use it for:** one response format, timing, caching, hiding fields.

**Example 1: the same response format everywhere**

```ts
@Injectable()
export class ResponseInterceptor<T> implements NestInterceptor<T, { success: boolean; data: T }> {
  intercept(context: ExecutionContext, next: CallHandler<T>) {
    // before the controller
    return next.handle().pipe(
      map((data) => ({ success: true, data })), // after the controller
    );
  }
}
// { "id": 1 }  →  { "success": true, "data": { "id": 1 } }
```

**Example 2: how long did it take**

```ts
@Injectable()
export class TimingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(TimingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler) {
    const start = Date.now();
    const name = context.getHandler().name;

    return next.handle().pipe(
      finalize(() => this.logger.log(`${name} took ${Date.now() - start}ms`)),
    );
  }
}
```

`next.handle()` runs the controller. If you don't call it, the controller never runs. This is how caching works.

| RxJS operator | Use |
|---|---|
| `map` | Change the response |
| `tap` | Do something, don't change it |
| `catchError` | Handle an error |
| `finalize` | Always run at the end, even after an error |

[⬆ Topics](#topics)

---

## 5. Pipes

**What:** works on the data just before your method receives it. It does two jobs:
- **Validate:** is the data correct? If not, send `400`.
- **Transform:** change it, such as `"5"` to `5`.

```ts
@Controller('products')
export class ProductController {
  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return { id }; // a real number
  }
}
```

**The pipe you will use most** is `ValidationPipe`, in `main.ts`:

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
```

More about pipes is in `validation-and-errors.md`.

[⬆ Topics](#topics)

---

## 6. Exception Filters

**What:** catches errors and decides what the client gets.

**Without your own filter,** NestJS already does this:

| You throw | Client gets |
|---|---|
| `NotFoundException` | `404` with your message |
| `new Error('...')` | `500` "Internal server error" |

**With your own filter:**

```ts
@Catch(HttpException)
export class HttpErrorFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost): void {
    const response = host.switchToHttp().getResponse<Response>();

    response.status(exception.getStatus()).json({
      success: false,
      message: exception.message,
    });
  }
}
```

- `@Catch(HttpException)` catches only HTTP exceptions.
- `@Catch()` catches everything.

It handles errors from guards, interceptors, pipes, controllers and services.

[⬆ Topics](#topics)

---

## 7. Which One to Use

| I want to... | Use |
|---|---|
| Check if the user is logged in | Guard |
| Check the role | Guard |
| Add a request id | Middleware |
| Use an Express package (cookies, compression) | Middleware |
| Validate the body | Pipe |
| Turn a string into a number | Pipe |
| Use the same response format | Interceptor |
| Measure the time | Interceptor |
| Cache a response | Interceptor |
| Use the same error format | Exception filter |

**The most asked comparison:**

| | Middleware | Guard | Interceptor |
|---|---|---|---|
| Runs | First | After middleware | Before and after the controller |
| Job | General request work | Allow or block | Change or watch |
| Knows which method will run? | No | Yes | Yes |
| Can change the response data? | Not easily | No | Yes |

[⬆ Topics](#topics)

---

## 8. Route, Controller and Global Level

Guards, interceptors, pipes and filters can be used at three levels.

```ts
@Controller('orders')
@UseGuards(AuthGuard) // controller level: all routes here
export class OrderController {
  @Get()
  @UseInterceptors(TimingInterceptor) // route level: only this route
  findAll() {
    return [];
  }
}
```

**Global level, two ways:**

```ts
// Way 1: main.ts. Simple, but you create the object, so nothing can be injected
app.useGlobalGuards(new SimpleGuard());

// Way 2: in a module. NestJS creates it, so injection works
@Module({
  providers: [
    { provide: APP_GUARD, useClass: AuthGuard },
    { provide: APP_INTERCEPTOR, useClass: TimingInterceptor },
  ],
})
export class AppModule {}
```

Also available: `APP_PIPE` and `APP_FILTER`.

**Order between the levels:**

| | Order |
|---|---|
| Guards | Global → controller → route |
| Interceptors (before) | Global → controller → route |
| Pipes | Global → controller → route |
| Interceptors (after) | Route → controller → global |
| Filters | Route → controller → global |

**Filters:** the closest matching filter handles the error, and the others don't run.

[⬆ Topics](#topics)

---

## 9. Full Example: See the Order

```ts
@Injectable()
class DemoMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction): void {
    console.log('1. middleware');
    next();
  }
}

@Injectable()
class DemoGuard implements CanActivate {
  canActivate(): boolean {
    console.log('2. guard');
    return true;
  }
}

@Injectable()
class DemoInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler) {
    console.log('3. interceptor before');
    return next.handle().pipe(tap(() => console.log('6. interceptor after')));
  }
}

@Injectable()
class DemoPipe implements PipeTransform {
  transform(value: string): number {
    console.log('4. pipe');
    const id = Number(value);
    if (Number.isNaN(id)) throw new BadRequestException('id must be a number');
    return id;
  }
}

@Catch()
class DemoFilter implements ExceptionFilter {
  catch(exception: Error, host: ArgumentsHost): void {
    console.log('filter:', exception.message);
    host.switchToHttp().getResponse<Response>().status(400).json({ success: false });
  }
}

@Controller('orders')
@UseGuards(DemoGuard)
@UseInterceptors(DemoInterceptor)
@UseFilters(DemoFilter)
export class OrderController {
  @Get(':id')
  findOne(@Param('id', DemoPipe) id: number) {
    console.log('5. controller');
    return { id };
  }
}

@Module({ controllers: [OrderController] })
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer): void {
    consumer.apply(DemoMiddleware).forRoutes(OrderController);
  }
}
```

**`GET /orders/5` prints:**

```
1. middleware
2. guard
3. interceptor before
4. pipe
5. controller
6. interceptor after
```

**`GET /orders/abc` prints:**

```
1. middleware
2. guard
3. interceptor before
4. pipe
filter: id must be a number
```

The pipe failed, so the controller never ran.

[⬆ Topics](#topics)

---

## 10. Interview Questions

**1. What is the request lifecycle in NestJS?**
Middleware, guards, interceptors (before), pipes, controller and service, interceptors (after), then the response. Exception filters handle errors.

**2. What is the difference between middleware and a guard?**
Middleware runs first and does not know which method will run. A guard has the `ExecutionContext`, so it can read metadata such as `@Roles()`. Use guards for access checks.

**3. What is the difference between a guard and an interceptor?**
A guard decides if the request can continue. An interceptor runs before and after the controller and can change the response.

**4. What is the difference between a pipe and an interceptor?**
A pipe works on the input of a method: it validates or transforms it. An interceptor wraps the whole call and can also change the output.

**5. Do guards run before or after pipes?**
Before. There is no need to validate data for a user who is not allowed. This also means a guard sees the raw, unvalidated body.

**6. What is `ExecutionContext`?**
An object with details about the current call. It gives you the request, the controller class and the method. It is used in guards and interceptors.

**7. How do you apply a guard to the whole app?**
With `APP_GUARD` in a module, so it can use injected services. `app.useGlobalGuards()` also works, but without injection.

**8. How do you make one route public when the guard is global?**
Create a `@Public()` decorator with `SetMetadata`, and let the guard read it with `Reflector` and return `true`.

**9. How do you return the same response format from every API?**
Use a global interceptor with the RxJS `map` operator.

**10. What happens when a guard returns `false`?**
NestJS sends `403 Forbidden`. To send `401`, throw `UnauthorizedException` in the guard.

**11. In which order do global, controller and route guards run?**
Global first, then controller, then route. For filters it is the opposite: the closest one handles the error.

[⬆ Topics](#topics)
