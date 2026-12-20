# NestJS Decorators

## Topics

1. [What is a Decorator](#1-what-is-a-decorator)
2. [Types of Decorators](#2-types-of-decorators)
3. [Metadata and Reflector](#3-metadata-and-reflector)
4. [Custom Decorator: @CurrentUser()](#4-custom-decorator-currentuser)
5. [Custom Decorator: @Roles()](#5-custom-decorator-roles)
6. [Custom Decorator: @LogTime()](#6-custom-decorator-logtime)
7. [Combining Decorators](#7-combining-decorators)
8. [Order of Decorators](#8-order-of-decorators)
9. [Interview Questions](#9-interview-questions)

---

## 1. What is a Decorator

**What:** a function that adds extra information or behaviour to a class, method, property or parameter. You use it with `@`.

```ts
function Hello(target: Function): void {
  console.log(`Class loaded: ${target.name}`);
}

@Hello
class ShopService {}
// prints "Class loaded: ShopService"
```

It runs **once, when the class is loaded**. It does not run on every request or every `new`.

**Decorator with a value:** a function that returns a decorator.

```ts
function Label(text: string) {
  return (target: Function): void => {
    console.log(`${text}: ${target.name}`);
  };
}

@Label('Service')
class CartService {}
```

**In NestJS:** most decorators only attach a note (metadata) to your code. NestJS reads those notes at startup.

`@Get('products')` means: "note: this method handles GET /products".

[⬆ Topics](#topics)

---

## 2. Types of Decorators

| Type | Goes on | NestJS examples |
|---|---|---|
| Class | A class | `@Module()`, `@Controller()`, `@Injectable()` |
| Method | A method | `@Get()`, `@Post()`, `@UseGuards()` |
| Property | A field | `@IsString()`, `@Column()` |
| Parameter | A method or constructor parameter | `@Body()`, `@Param()`, `@Inject()` |

```ts
class CreateProductDto {
  @IsString() // property
  name: string;
}

@Controller('products') // class
export class ProductController {
  @Post() // method
  create(@Body() dto: CreateProductDto) { // parameter
    return dto;
  }
}
```

**Remember:** decorators need `experimentalDecorators` and `emitDecoratorMetadata` in `tsconfig.json`. The NestJS CLI turns both on for you.

[⬆ Topics](#topics)

---

## 3. Metadata and Reflector

**What:** metadata is extra data attached to a class or method.

- **`SetMetadata(key, value)`** writes it.
- **`Reflector`** reads it.

```ts
export const IS_PUBLIC = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC, true);
```

```ts
@Controller('products')
export class ProductController {
  @Public() // attach the note
  @Get()
  findAll() {
    return [];
  }
}

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC, [
      context.getHandler(), // the method
      context.getClass(),   // the controller
    ]);

    if (isPublic) return true;

    const request = context.switchToHttp().getRequest();
    return Boolean(request.headers.authorization); // a real app verifies the token
  }
}
```

**`getAllAndOverride`** checks the method first, then the controller. So a method can override its controller.

[⬆ Topics](#topics)

---

## 4. Custom Decorator: @CurrentUser()

**Problem:** writing `req.user` in every controller method.

```ts
@Controller('profile')
export class BadProfileController {
  @Get()
  getProfile(@Req() req: any) {
    return req.user; // no type, and tied to the request object
  }
}
```

**Solution:** your own parameter decorator with `createParamDecorator`.

```ts
interface AuthUser {
  id: number;
  email: string;
}

export const CurrentUser = createParamDecorator(
  (field: keyof AuthUser | undefined, context: ExecutionContext) => {
    const request = context.switchToHttp().getRequest();
    const user: AuthUser | undefined = request.user; // set by your auth guard
    return field ? user?.[field] : user;
  },
);
```

**Use it:**

```ts
@Controller('profile')
export class ProfileController {
  @Get()
  getProfile(@CurrentUser() user: AuthUser) {
    return user;
  }

  @Get('email')
  getEmail(@CurrentUser('email') email: string) {
    return email;
  }
}
```

| Part | Meaning |
|---|---|
| First parameter (`field`) | What you pass in: `@CurrentUser('email')` |
| `context` | Gives you the current request |
| Return value | What your method receives |

Unlike most decorators, this inner function runs **on every request**.

[⬆ Topics](#topics)

---

## 5. Custom Decorator: @Roles()

**Goal:** only admins can delete a product.

**Step 1:** the decorator attaches the allowed roles.

```ts
export enum Role {
  ADMIN = 'admin',
  USER = 'user',
}

export const ROLES_KEY = 'roles';
export const Roles = (...roles: Role[]) => SetMetadata(ROLES_KEY, roles);
```

**Step 2:** the guard reads them and decides.

```ts
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const roles = this.reflector.getAllAndOverride<Role[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!roles) return true; // no @Roles(), so everyone can enter

    const { user } = context.switchToHttp().getRequest();
    return roles.includes(user?.role);
  }
}
```

**Step 3:** use it.

```ts
@Controller('products')
@UseGuards(RolesGuard)
export class ProductController {
  @Roles(Role.ADMIN)
  @Delete(':id')
  remove(@Param('id') id: string) {
    return { deleted: id };
  }
}
```

If the role does not match, NestJS sends `403 Forbidden`.

**Common mistake:** adding `@Roles()` without the guard. The decorator only attaches a note. The **guard** does the checking.

[⬆ Topics](#topics)

---

## 6. Custom Decorator: @LogTime()

**What:** a method decorator can wrap a method and add behaviour around it.

```ts
function LogTime() {
  return (target: object, name: string, descriptor: PropertyDescriptor): void => {
    const original = descriptor.value;

    descriptor.value = async function (...args: unknown[]) {
      const start = Date.now();
      try {
        return await original.apply(this, args); // run the real method
      } finally {
        console.log(`${name} took ${Date.now() - start}ms`);
      }
    };
  };
}

@Injectable()
export class ReportService {
  @LogTime()
  async createReport(): Promise<string> {
    return 'done';
  }
}
```

**Remember:**
- Use `function`, not an arrow function, so that `this` still works.
- Use this for service methods. For controllers, an **interceptor** is the better tool.

[⬆ Topics](#topics)

---

## 7. Combining Decorators

**Problem:** the same group of decorators on many routes.
**Solution:** join them into one with `applyDecorators`.

```ts
export const Auth = (...roles: Role[]) =>
  applyDecorators(
    SetMetadata('roles', roles),
    UseGuards(AuthGuard, RolesGuard),
  );

@Controller('admin')
export class AdminController {
  @Auth(Role.ADMIN) // one line instead of two
  @Get('reports')
  getReports() {
    return [];
  }
}
```

`AuthGuard` runs first and finds the user. Then `RolesGuard` checks the role.

[⬆ Topics](#topics)

---

## 8. Order of Decorators

Decorators on one method are applied from **bottom to top**.

```ts
function Step(name: string) {
  return (target: object, key: string, descriptor: PropertyDescriptor): void => {
    console.log(name);
  };
}

class OrderDemo {
  @Step('second')
  @Step('first')
  run(): void {}
}
// prints: first, second
```

**In NestJS:** for `@Get()`, `@Roles()` and `@UseGuards()` the order usually does not matter, because they only attach notes.

[⬆ Topics](#topics)

---

## 9. Interview Questions

**1. What is a decorator?**
A function that adds metadata or behaviour to a class, method, property or parameter. It is applied once, when the class is loaded.

**2. How does NestJS use decorators?**
Decorators like `@Controller()` and `@Get()` store metadata. NestJS reads it at startup to register routes and inject dependencies.

**3. What is `Reflector`?**
A helper class that reads metadata. It is mostly used in guards, for example to read the roles set by `@Roles()`.

**4. How do you create a custom parameter decorator?**
With `createParamDecorator`. It receives your argument and the `ExecutionContext`, and what it returns is passed to the method.

**5. How does role-based access work in NestJS?**
`@Roles()` stores the allowed roles with `SetMetadata`. A guard reads them with `Reflector` and compares them with the user's role.

**6. What is the difference between `getAllAndOverride` and `getAllAndMerge`?**
`getAllAndOverride` returns the first value found, so the method wins over the controller. `getAllAndMerge` joins the values of both.

**7. What does `applyDecorators` do?**
It joins many decorators into one reusable decorator, such as `@Auth(Role.ADMIN)`.

**8. Why is `emitDecoratorMetadata` needed?**
It saves the constructor parameter types so they exist at runtime. NestJS uses them to know what to inject.

[⬆ Topics](#topics)
