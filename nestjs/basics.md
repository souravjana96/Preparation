# NestJS Basics

Examples use a small **online shop** (products, orders, payments).

## Topics

1. [What is NestJS](#1-what-is-nestjs)
2. [How the App Starts](#2-how-the-app-starts)
3. [Modules](#3-modules)
4. [Controllers](#4-controllers)
5. [Reading Request Data](#5-reading-request-data)
6. [Services](#6-services)
7. [DTOs](#7-dtos)
8. [Config and .env](#8-config-and-env)
9. [Full Example: Product Module](#9-full-example-product-module)
10. [Interview Questions](#10-interview-questions)

---

## 1. What is NestJS

**What:** a Node.js framework for building backend apps with TypeScript. By default it runs on top of Express.

**Problem:** Express gives you no fixed structure, so every project looks different.
**Solution:** NestJS gives you a clear structure and ready tools.

| | Express | NestJS |
|---|---|---|
| Structure | You decide | Modules, controllers, services |
| TypeScript | You set it up | Built in |
| Dependency injection | No | Yes |
| Validation, guards | Add it yourself | Built-in support |
| Good for | Small apps | Medium and large apps |

**The three main parts:**

```
Request → Controller → Service → Database
          (routes)     (logic)

Module = groups a controller and its services together
```

[⬆ Topics](#topics)

---

## 2. How the App Starts

**What:** `main.ts` is the first file that runs. It creates the app and starts the server.

```ts
// main.ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api'); // all routes start with /api
  app.enableCors();           // allow requests from other websites
  app.useGlobalPipes(new ValidationPipe({ whitelist: true })); // validate DTOs

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

**What happens at startup:**
1. NestJS reads `AppModule` (the root module).
2. It finds all the other modules through `imports`.
3. It creates the services and passes them where they are needed.
4. It registers the routes.
5. The server starts listening.

**Use `main.ts` for:** settings that apply to the whole app.

[⬆ Topics](#topics)

---

## 3. Modules

**What:** a module groups related code. Usually there is one module per feature.

```ts
@Module({
  imports: [PaymentModule],        // modules I need
  controllers: [OrderController],  // my routes
  providers: [OrderService],       // my services
  exports: [OrderService],         // what other modules can use
})
export class OrderModule {}
```

| Field | Meaning |
|---|---|
| `imports` | Other modules I need |
| `controllers` | Classes that handle routes |
| `providers` | Services that NestJS creates |
| `exports` | Providers I share with other modules |

**The root module** joins everything:

```ts
@Module({
  imports: [OrderModule, PaymentModule],
})
export class AppModule {}
```

**Real use:** `OrderService` needs `PaymentService`, which lives in another module.

1. `PaymentModule` puts `PaymentService` in `exports`.
2. `OrderModule` puts `PaymentModule` in `imports`.
3. `OrderService` can now inject `PaymentService`.

**Common mistake:** forgetting `exports`. Providers are private to their module by default, so you get the error "Nest can't resolve dependencies".

**Another mistake:** adding `PaymentService` to the `providers` of `OrderModule` too. That creates a second copy of the service. Import the module instead.

[⬆ Topics](#topics)

---

## 4. Controllers

**What:** a controller receives the request and returns the response.

```ts
@Controller('products') // base path: /products
export class ProductController {
  constructor(private readonly productService: ProductService) {}

  @Get() // GET /products
  findAll() {
    return this.productService.findAll();
  }

  @Get(':id') // GET /products/5
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.productService.findOne(id);
  }

  @Delete(':id') // DELETE /products/5
  @HttpCode(204)
  remove(@Param('id', ParseIntPipe) id: number) {
    this.productService.remove(id);
  }
}
```

**Good to know:**
- Return an object and NestJS sends it as JSON.
- The default status is `200`, but `201` for `@Post()`. Change it with `@HttpCode()`.

**Rule:** keep controllers thin. No business logic and no database code here.

**Common mistake:** putting `:id` before a fixed route. Order matters.

```ts
@Controller('items')
export class ItemController {
  @Get('popular') // must come first
  findPopular() {
    return [];
  }

  @Get(':id') // if this came first, 'popular' would be read as an id
  findOne(@Param('id') id: string) {
    return { id };
  }
}
```

[⬆ Topics](#topics)

---

## 5. Reading Request Data

| Decorator | Reads | Example |
|---|---|---|
| `@Param('id')` | Part of the URL | `/products/5` |
| `@Query('page')` | After the `?` | `/products?page=2` |
| `@Body()` | JSON body | `{ "name": "Phone" }` |
| `@Headers('x-api-key')` | A header | `x-api-key: abc` |
| `@Req()` | The full request | Rarely needed |

```ts
@Controller('orders')
export class OrderController {
  @Get()
  findAll(@Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number) {
    return { page };
  }

  @Patch(':id')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: UpdateOrderDto,
  ) {
    return { id, ...dto };
  }
}
```

**Param or query?**
- **Param:** which item → `/orders/5`
- **Query:** filter, sort, page → `/orders?status=paid`

**Remember:** params and queries always arrive as strings. Use `ParseIntPipe` to get a number.

**Common mistake:** using `@Res()` and then returning a value. With `@Res()` you must send the response yourself, or the request hangs. Avoid it unless you need it.

[⬆ Topics](#topics)

---

## 6. Services

**What:** a class that holds the business logic. `@Injectable()` lets NestJS create it and inject other classes into it.

```ts
interface Product {
  id: number;
  name: string;
  price: number;
}

@Injectable()
export class ProductService {
  private products: Product[] = [{ id: 1, name: 'Phone', price: 500 }];

  findOne(id: number): Product {
    const product = this.products.find((p) => p.id === id);

    if (!product) {
      throw new NotFoundException('Product not found'); // sends a 404
    }

    return product;
  }
}
```

**Why not write this in the controller?**
- **Reuse:** other services, cron jobs and queues can call it too.
- **Testing:** you can test the logic without HTTP.

| Controller | Service |
|---|---|
| Knows about HTTP | Knows about the business |
| Reads the request | Does the work |
| Calls a service | Calls the database or other services |

**Provider or service?** A provider is anything NestJS can inject. A service is the most common kind of provider.

**Remember:** by default there is only one copy of each service for the whole app (a singleton). Never store one user's data in a service field, because all users share it.

[⬆ Topics](#topics)

---

## 7. DTOs

**What:** Data Transfer Object. A class that describes the data coming in, with validation rules.

```ts
export class CreateProductDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsNumber()
  @Min(1)
  price: number;

  @IsOptional()
  @IsString()
  description?: string;
}
```

```ts
@Controller('products')
export class ProductController {
  @Post()
  create(@Body() dto: CreateProductDto) {
    return dto; // already validated
  }
}
```

If the data is wrong, NestJS sends a `400` error and your method does not run.

**Why a class and not an interface?** An interface is gone at runtime, so there is nothing to validate with.

**DTO or entity?**

| DTO | Entity |
|---|---|
| Shape of the request or response | Shape of the database table |
| Changes with the API | Changes with the database |

**Common mistake:** adding the decorators but forgetting `ValidationPipe` in `main.ts`. Then nothing is validated.

[⬆ Topics](#topics)

---

## 8. Config and .env

**What:** keep secrets and settings outside the code.

```
# .env  (never commit this file)
PORT=3000
JWT_SECRET=my-secret
```

Install `@nestjs/config`, then load it once:

```ts
@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })], // no need to import it again
})
export class AppModule {}
```

Use it in any service:

```ts
@Injectable()
export class TokenService {
  private readonly secret: string;

  constructor(config: ConfigService) {
    this.secret = config.getOrThrow<string>('JWT_SECRET');
  }
}
```

| Method | If the value is missing |
|---|---|
| `get('KEY')` | Returns `undefined` |
| `get('KEY', 'default')` | Returns the default |
| `getOrThrow('KEY')` | Throws an error |

Use `getOrThrow` for anything the app cannot run without. Here the app stops at startup, not later when a user logs in.

**Remember:** values from `.env` are always strings. `get<number>('PORT')` does not convert it, so use `Number(...)`.

[⬆ Topics](#topics)

---

## 9. Full Example: Product Module

```
src/
├── main.ts
├── app.module.ts
└── product/
    ├── dto/create-product.dto.ts
    ├── product.controller.ts
    ├── product.service.ts
    └── product.module.ts
```

```ts
// dto/create-product.dto.ts
export class CreateProductDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsNumber()
  @Min(1)
  price: number;
}

// product.service.ts
export interface Product extends CreateProductDto {
  id: number;
}

@Injectable()
export class ProductService {
  private products: Product[] = []; // a real app uses a database
  private nextId = 1;

  findAll(): Product[] {
    return this.products;
  }

  findOne(id: number): Product {
    const product = this.products.find((p) => p.id === id);
    if (!product) throw new NotFoundException('Product not found');
    return product;
  }

  create(dto: CreateProductDto): Product {
    const product = { id: this.nextId++, ...dto };
    this.products.push(product);
    return product;
  }
}

// product.controller.ts
@Controller('products')
export class ProductController {
  constructor(private readonly productService: ProductService) {}

  @Get()
  findAll(): Product[] {
    return this.productService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number): Product {
    return this.productService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateProductDto): Product {
    return this.productService.create(dto);
  }
}

// product.module.ts
@Module({
  controllers: [ProductController],
  providers: [ProductService],
  exports: [ProductService],
})
export class ProductModule {}
```

**What happens on `POST /products`:**
1. `ValidationPipe` checks the body against `CreateProductDto`.
2. The controller gets the valid data and calls the service.
3. The service creates the product and returns it.
4. NestJS sends it as JSON with status `201`.

**Shortcut:** `nest g resource product` creates all these files for you.

[⬆ Topics](#topics)

---

## 10. Interview Questions

**1. Why use NestJS over Express?**
It gives a fixed structure, TypeScript, dependency injection and built-in support for validation and guards. This keeps large apps easy to maintain and test. It still uses Express inside by default.

**2. What is a module?**
A class with `@Module()` that groups related controllers and providers. Every app has at least one, the root module.

**3. What is the difference between `imports`, `providers` and `exports`?**
`imports` are modules I need, `providers` are the services I create, and `exports` are the providers I share with others.

**4. How do you use a service from another module?**
Export the service from its module, then import that module where you need it.

**5. What is the difference between a controller and a service?**
A controller handles HTTP: it reads the request and returns the response. A service holds the business logic and can be reused anywhere.

**6. What does `@Injectable()` do?**
It marks a class so that NestJS can manage it and inject its dependencies.

**7. What is the difference between a provider and a service?**
A provider is anything NestJS can inject, such as a service, a repository, a factory or a plain value. A service is one kind of provider.

**8. Why is a DTO a class and not an interface?**
Interfaces are removed when the code compiles. A class exists at runtime, so `ValidationPipe` can read its rules.

**9. What is the difference between `@Param` and `@Query`?**
`@Param` reads part of the path and identifies an item. `@Query` reads values after `?`, used for filters and paging.

**10. Are services singletons?**
Yes, by default one copy is shared by the whole app. So don't keep data of a single request in a service field.

**11. How do you manage environment variables?**
With `@nestjs/config`. Load `ConfigModule.forRoot({ isGlobal: true })` once, then inject `ConfigService`. Use `getOrThrow` for required values.

[⬆ Topics](#topics)
