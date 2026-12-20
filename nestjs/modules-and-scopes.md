# NestJS Modules and Scopes

## Topics

1. [Sharing a Provider](#1-sharing-a-provider)
2. [Global Modules](#2-global-modules)
3. [Dynamic Modules: forRoot](#3-dynamic-modules-forroot)
4. [forRootAsync](#4-forrootasync)
5. [forFeature](#5-forfeature)
6. [Provider Scopes](#6-provider-scopes)
7. [The Request Scope Problem](#7-the-request-scope-problem)
8. [Circular Dependency](#8-circular-dependency)
9. [Lifecycle Hooks](#9-lifecycle-hooks)
10. [Interview Questions](#10-interview-questions)

---

## 1. Sharing a Provider

**What:** providers are private to their module. To share one, export it.

```ts
@Injectable()
export class PaymentService {}

@Module({
  providers: [PaymentService],
  exports: [PaymentService], // share it
})
export class PaymentModule {}

@Module({
  imports: [PaymentModule], // now PaymentService can be injected here
})
export class OrderModule {}

@Module({
  imports: [PaymentModule], // the same PaymentService object
})
export class RefundModule {}
```

Modules are singletons too. Both modules get the **same** `PaymentService`.

**Re-export:** a module can also export a module that it imports.

```ts
@Module({
  imports: [PaymentModule],
  exports: [PaymentModule], // whoever imports SharedModule gets PaymentModule too
})
export class SharedModule {}
```

[⬆ Topics](#topics)

---

## 2. Global Modules

**What:** with `@Global()`, the exported providers can be used everywhere without importing the module again.

```ts
@Injectable()
export class LoggerService {}

@Global()
@Module({
  providers: [LoggerService],
  exports: [LoggerService], // still needed
})
export class LoggerModule {}
```

Import it **once**, in `AppModule`.

**Good for:** logger, config, database connection.

**Don't overuse it.** If everything is global, you can no longer see which module needs what.

[⬆ Topics](#topics)

---

## 3. Dynamic Modules: forRoot

**What:** a module that takes settings. A static method returns the module with your options.

**Problem:** one SMS module, but every app has a different API key.

```ts
export interface SmsOptions {
  apiKey: string;
}

export const SMS_OPTIONS = Symbol('SMS_OPTIONS');

@Injectable()
export class SmsService {
  constructor(@Inject(SMS_OPTIONS) private readonly options: SmsOptions) {}

  send(phone: string): string {
    return `sent to ${phone} with ${this.options.apiKey}`;
  }
}

@Module({})
export class SmsModule {
  static forRoot(options: SmsOptions): DynamicModule {
    return {
      module: SmsModule,
      providers: [{ provide: SMS_OPTIONS, useValue: options }, SmsService],
      exports: [SmsService],
    };
  }
}
```

**Use it:**

```ts
@Module({
  imports: [SmsModule.forRoot({ apiKey: 'abc' })],
})
export class AppModule {}
```

You already use this: `ConfigModule.forRoot()`, `TypeOrmModule.forRoot()`.

| | Static module | Dynamic module |
|---|---|---|
| Import | `PaymentModule` | `SmsModule.forRoot({...})` |
| Settings | Fixed | You pass them in |

[⬆ Topics](#topics)

---

## 4. forRootAsync

**Problem:** the API key is in `.env`, so you need `ConfigService` first.
**Solution:** pass a factory instead of a value.

```ts
interface SmsAsyncOptions {
  inject: InjectionToken[];
  useFactory: (...args: any[]) => SmsOptions | Promise<SmsOptions>;
}

@Module({})
export class SmsModule {
  static forRootAsync(options: SmsAsyncOptions): DynamicModule {
    return {
      module: SmsModule,
      providers: [
        {
          provide: SMS_OPTIONS,
          inject: options.inject,
          useFactory: options.useFactory,
        },
        SmsService,
      ],
      exports: [SmsService],
    };
  }
}
```

**Use it:**

```ts
@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    SmsModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        apiKey: config.getOrThrow<string>('SMS_API_KEY'),
      }),
    }),
  ],
})
export class AppModule {}
```

Most libraries give you this method, so you will **use** it far more often than you write it.

[⬆ Topics](#topics)

---

## 5. forFeature

These names are only a convention, but almost every library follows them:

| Method | Meaning | Example |
|---|---|---|
| `forRoot` | Set up once for the whole app | Database connection |
| `forRootAsync` | Same, but settings come from a service | Connection from `.env` |
| `forFeature` | Use that setup in one module | Entities of this module |
| `register` | New settings on every import | `JwtModule.register()` |

```ts
// app.module.ts: connect once
@Module({
  imports: [TypeOrmModule.forRoot({ type: 'postgres', url: 'postgres://...' })],
})
export class AppModule {}

// user.module.ts: the entities I need here
@Module({
  imports: [TypeOrmModule.forFeature([User])],
})
export class UserModule {}
```

[⬆ Topics](#topics)

---

## 6. Provider Scopes

**What:** scope decides how many objects of a provider are created.

| Scope | A new object | Use it for |
|---|---|---|
| `DEFAULT` (singleton) | Once for the whole app | Almost everything |
| `REQUEST` | For every request | Data of one request, such as a tenant |
| `TRANSIENT` | For every class that injects it | A logger with its own name |

```ts
@Injectable() // DEFAULT
export class ProductService {}

@Injectable({ scope: Scope.REQUEST })
export class TenantService {
  constructor(@Inject(REQUEST) private readonly request: Request) {}

  getTenantId(): string | undefined {
    return this.request.header('x-tenant-id');
  }
}

@Injectable({ scope: Scope.TRANSIENT })
export class AppLogger {
  private name = '';

  setName(name: string): void {
    this.name = name; // does not change the logger of other classes
  }
}
```

**Why is singleton the default?** It is fast and uses less memory. It is safe as long as you don't store the data of one request in a field.

```ts
@Injectable()
export class BadCartService {
  private userId = 0; // shared by every user: user B can overwrite user A
}
```

Pass such data as a method parameter instead.

[⬆ Topics](#topics)

---

## 7. The Request Scope Problem

**Request scope spreads upward.** If a service is request-scoped, everything that injects it becomes request-scoped too.

```
OrderController  → becomes REQUEST
   ↓ injects
OrderService     → becomes REQUEST
   ↓ injects
TenantService    (REQUEST)
```

All three are created again on every request, which makes the app slower.

**Better options:**
1. Pass the value as a method parameter.
2. Use `AsyncLocalStorage` (the `nestjs-cls` package makes it easy).

Use request scope only when you really need it.

[⬆ Topics](#topics)

---

## 8. Circular Dependency

**What:** A needs B, and B needs A. NestJS does not know which one to create first.

```
OrderService → PaymentService → OrderService → ...
```

**Best fix: remove the circle.**
- Move the shared code into a third service that both can use.
- Or send an event. `PaymentService` says "payment done" and `OrderService` listens.

```ts
// after a payment, instead of calling OrderService:
@Injectable()
export class PaymentEventsService {
  constructor(private readonly events: EventEmitter2) {}

  markPaid(orderId: number): void {
    this.events.emit('payment.completed', { orderId });
  }
}

@Injectable()
export class OrderListener {
  @OnEvent('payment.completed')
  handlePaid(payload: { orderId: number }): void {
    // update the order here
  }
}
```

**Quick fix: `forwardRef()`.** It tells NestJS "this class will be ready later". Use it on **both** sides.

```ts
// order.service.ts
@Injectable()
export class OrderService {
  constructor(
    @Inject(forwardRef(() => PaymentService))
    private readonly paymentService: PaymentService,
  ) {}
}

// payment.service.ts
@Injectable()
export class PaymentService {
  constructor(
    @Inject(forwardRef(() => OrderService))
    private readonly orderService: OrderService,
  ) {}
}
```

If the two **modules** import each other, they need it too:

```ts
@Module({ imports: [forwardRef(() => PaymentModule)] })
export class OrderModule {}

@Module({ imports: [forwardRef(() => OrderModule)] })
export class PaymentModule {}
```

**Remember:** `forwardRef` hides the problem. A circle usually means that the code should be split differently.

[⬆ Topics](#topics)

---

## 9. Lifecycle Hooks

**What:** methods that NestJS calls when the app starts and stops.

| Hook | When it runs | Use it for |
|---|---|---|
| `onModuleInit` | The module is ready | Connect, load data |
| `onApplicationBootstrap` | All modules are ready | Start background work |
| `onModuleDestroy` | The app starts to stop | Stop taking new jobs |
| `onApplicationShutdown` | Connections are closed | Last cleanup |

```ts
@Injectable()
export class DatabaseService implements OnModuleInit, OnApplicationShutdown {
  async onModuleInit(): Promise<void> {
    console.log('connected');
  }

  async onApplicationShutdown(signal?: string): Promise<void> {
    console.log('disconnected');
  }
}
```

**Why not use the constructor?** A constructor cannot be `async`. NestJS waits for `onModuleInit` to finish before it starts the app.

**Common mistake:** the shutdown hooks don't run on `Ctrl+C` or when Docker stops the app. Turn them on in `main.ts`:

```ts
app.enableShutdownHooks();
```

[⬆ Topics](#topics)

---

## 10. Interview Questions

**1. How do you share a service between modules?**
Export it from its module and import that module where you need it. Both get the same object.

**2. What does `@Global()` do?**
It makes the exported providers of a module available everywhere, without importing the module each time. Use it only for things like config and logging.

**3. What is a dynamic module?**
A module that is configured when you import it, usually with a static method such as `forRoot()` that returns a `DynamicModule`.

**4. What is the difference between `forRoot` and `forFeature`?**
`forRoot` sets something up once for the whole app, such as a database connection. `forFeature` registers what one module needs from it, such as its entities.

**5. When do you use `forRootAsync`?**
When the settings come from another provider or from async work, such as reading them from `ConfigService`.

**6. What are the provider scopes?**
`DEFAULT` is one object for the app, `REQUEST` is one per request, and `TRANSIENT` is one per class that injects it.

**7. What is the problem with request scope?**
It spreads to everything that injects it, so many objects are created on every request. This makes the app slower.

**8. What is a circular dependency and how do you fix it?**
Two classes or modules need each other. Best is to move the shared code out or use events. `forwardRef()` on both sides is the quick fix.

**9. What is the difference between the constructor and `onModuleInit`?**
The constructor only receives dependencies. `onModuleInit` runs after they are ready and can be async, so connect or load data there.

**10. How do you shut down an app cleanly?**
Call `app.enableShutdownHooks()` and close the connections in `onApplicationShutdown` or `onModuleDestroy`.

[⬆ Topics](#topics)
