# NestJS Validation and Errors

## Topics

1. [Setting up ValidationPipe](#1-setting-up-validationpipe)
2. [ValidationPipe Options](#2-validationpipe-options)
3. [Common Validation Rules](#3-common-validation-rules)
4. [Built-in Pipes](#4-built-in-pipes)
5. [Validating Query Params](#5-validating-query-params)
6. [Nested DTO](#6-nested-dto)
7. [Custom Pipe](#7-custom-pipe)
8. [Built-in Exceptions](#8-built-in-exceptions)
9. [Custom Exception](#9-custom-exception)
10. [Global Exception Filter](#10-global-exception-filter)
11. [Interview Questions](#11-interview-questions)

---

## 1. Setting up ValidationPipe

**What:** checks the incoming data against your DTO before the controller runs.

```
npm install class-validator class-transformer
```

```ts
// main.ts
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

**How it works:**
1. `class-transformer` turns the JSON into an object of your DTO class.
2. `class-validator` checks the rules.
3. If something is wrong, NestJS sends `400` with the list of problems.

```json
{
  "message": ["email must be an email"],
  "error": "Bad Request",
  "statusCode": 400
}
```

[⬆ Topics](#topics)

---

## 2. ValidationPipe Options

| Option | What it does |
|---|---|
| `whitelist` | Removes fields that are not in the DTO |
| `forbidNonWhitelisted` | Sends `400` for such fields instead (needs `whitelist`) |
| `transform` | Gives you a real DTO object, and converts simple params like `"5"` to `5` |

**Why `whitelist` matters for security:**

```ts
class RegisterDto {
  @IsEmail()
  email: string;

  @MinLength(8)
  password: string;
}
```

A user sends this:

```json
{ "email": "a@b.com", "password": "12345678", "role": "admin" }
```

Without `whitelist`, `role` reaches your code. If you save the whole body, the user becomes an admin. With `whitelist`, `role` is removed. This attack is called **mass assignment**.

[⬆ Topics](#topics)

---

## 3. Common Validation Rules

| Rule | Checks |
|---|---|
| `@IsString()`, `@IsInt()`, `@IsBoolean()` | The type |
| `@IsNotEmpty()` | Not empty |
| `@IsEmail()`, `@IsUUID()`, `@IsUrl()` | The format |
| `@Min(1)`, `@Max(100)` | Number range |
| `@MinLength(8)`, `@MaxLength(50)` | Text length |
| `@IsEnum(Role)`, `@IsIn(['asc', 'desc'])` | Allowed values |
| `@IsArray()`, `@ArrayNotEmpty()` | Lists |
| `@IsOptional()` | Skips the other rules if the value is missing |

```ts
export class CreateUserDto {
  @IsEmail({}, { message: 'Please enter a valid email' }) // your own message
  email: string;

  @MinLength(8)
  password: string;

  @IsArray()
  @IsString({ each: true }) // check every item
  tags: string[];

  @IsOptional()
  @IsInt()
  @Min(18)
  age?: number;
}
```

**For updates,** don't write everything again:

```ts
export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

[⬆ Topics](#topics)

---

## 4. Built-in Pipes

| Pipe | What it does |
|---|---|
| `ParseIntPipe` | `"5"` → `5` |
| `ParseBoolPipe` | `"true"` → `true` |
| `ParseUUIDPipe` | Checks for a valid UUID |
| `ParseEnumPipe` | Checks for a valid enum value |
| `DefaultValuePipe` | Gives a default if the value is missing |

```ts
enum OrderStatus {
  PENDING = 'pending',
  PAID = 'paid',
}

@Controller('orders')
export class OrderController {
  @Get('status/:status')
  findByStatus(@Param('status', new ParseEnumPipe(OrderStatus)) status: OrderStatus) {
    return { status };
  }

  @Get(':id')
  findOne(@Param('id', ParseUUIDPipe) id: string) {
    return { id };
  }
}
```

If the value is wrong, the client gets a `400`, and your method does not run.

[⬆ Topics](#topics)

---

## 5. Validating Query Params

**Problem:** query values are strings, so `@IsInt()` fails for `?page=2`.
**Solution:** convert first with `@Type()`, and set `transform: true` in the pipe.

```ts
export class PaginationDto {
  @IsOptional()
  @Type(() => Number) // from class-transformer
  @IsInt()
  @Min(1)
  page: number = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100) // stops someone from asking for a million rows
  limit: number = 10;
}

@Controller('products')
export class ProductController {
  @Get()
  findAll(@Query() query: PaginationDto) {
    return { page: query.page, limit: query.limit };
  }
}
```

[⬆ Topics](#topics)

---

## 6. Nested DTO

**What:** a DTO inside another DTO. You need **two** decorators.

```ts
class OrderItemDto {
  @IsInt()
  productId: number;

  @IsInt()
  @Min(1)
  quantity: number;
}

export class CreateOrderDto {
  @IsArray()
  @ArrayNotEmpty()
  @ValidateNested({ each: true }) // check the rules inside each item
  @Type(() => OrderItemDto)       // which class each item is
  items: OrderItemDto[];
}
```

For a single object, use `@ValidateNested()` without `each`.

**Common mistake:** forgetting `@Type()`. The items stay plain objects, so the rules in `OrderItemDto` are not applied.

[⬆ Topics](#topics)

---

## 7. Custom Pipe

**What:** your own rule or change. Implement `PipeTransform`.

```ts
@Injectable()
export class ParseDatePipe implements PipeTransform<string, Date> {
  transform(value: string): Date {
    const date = new Date(value);

    if (Number.isNaN(date.getTime())) {
      throw new BadRequestException('Invalid date');
    }

    return date;
  }
}

@Controller('reports')
export class ReportController {
  @Get()
  getReport(@Query('from', ParseDatePipe) from: Date) {
    return { from };
  }
}
```

What you return is what the method receives.

[⬆ Topics](#topics)

---

## 8. Built-in Exceptions

| Exception | Status | When |
|---|---|---|
| `BadRequestException` | 400 | Wrong data |
| `UnauthorizedException` | 401 | Not logged in |
| `ForbiddenException` | 403 | Not allowed |
| `NotFoundException` | 404 | Does not exist |
| `ConflictException` | 409 | Already exists |
| `InternalServerErrorException` | 500 | Something broke |

```ts
@Injectable()
export class UserService {
  private emails = ['a@b.com'];

  register(email: string): string {
    if (this.emails.includes(email)) {
      throw new ConflictException('Email already registered');
    }
    this.emails.push(email);
    return email;
  }
}
```

**Remember:** a normal `throw new Error('...')` becomes a `500`, and the client does not see your message.

**Common mistake:** catching an error and doing nothing with it. The client gets a success response for something that failed.

[⬆ Topics](#topics)

---

## 9. Custom Exception

**What:** your own exception for a business rule. Extend a built-in one.

```ts
export class OutOfStockException extends ConflictException {
  constructor(productName: string) {
    super(`${productName} is out of stock`);
  }
}

@Injectable()
export class StockService {
  reserve(name: string, stock: number): void {
    if (stock === 0) throw new OutOfStockException(name);
  }
}
```

**Why?** The name explains the problem, and the message is written in one place.

[⬆ Topics](#topics)

---

## 10. Global Exception Filter

**Goal:** every error has the same format, and unknown errors are logged but not shown to the client.

```ts
@Catch() // everything
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const http = host.switchToHttp();
    const request = http.getRequest<Request>();
    const response = http.getResponse<Response>();

    const isHttp = exception instanceof HttpException;
    const status = isHttp ? exception.getStatus() : 500;

    if (status >= 500) {
      this.logger.error(exception instanceof Error ? exception.stack : exception);
    }

    response.status(status).json({
      success: false,
      statusCode: status,
      message: isHttp ? this.getMessage(exception) : 'Internal server error',
      path: request.url,
      timestamp: new Date().toISOString(),
    });
  }

  private getMessage(exception: HttpException): string | string[] {
    const body = exception.getResponse();
    if (typeof body === 'string') return body;
    // ValidationPipe puts its list of problems in "message"
    return (body as { message?: string | string[] }).message ?? exception.message;
  }
}
```

**Register it** in `AppModule`:

```ts
@Module({
  providers: [{ provide: APP_FILTER, useClass: AllExceptionsFilter }],
})
export class AppModule {}
```

**The client gets:**

```json
{
  "success": false,
  "statusCode": 404,
  "message": "Product not found",
  "path": "/api/products/9",
  "timestamp": "2026-01-01T10:00:00.000Z"
}
```

**Remember:** never send the real message or stack of an unknown error. It can show SQL, file paths or secrets.

[⬆ Topics](#topics)

---

## 11. Interview Questions

**1. How does validation work in NestJS?**
`ValidationPipe` turns the body into a DTO object with `class-transformer` and checks it with `class-validator`. If it fails, the client gets a `400`.

**2. What do `whitelist` and `forbidNonWhitelisted` do?**
`whitelist` removes fields that are not in the DTO. `forbidNonWhitelisted` rejects the request instead. Both protect against mass assignment.

**3. What does `transform: true` do?**
It gives the controller a real DTO object instead of a plain one, and converts simple params, such as a string id to a number.

**4. What are the two jobs of a pipe?**
Validation and transformation.

**5. How do you validate a nested object?**
Use `@ValidateNested()` together with `@Type(() => ChildDto)`. For an array, add `{ each: true }`.

**6. How do you validate a number in the query string?**
Use `@Type(() => Number)` before the number rules, with `transform: true`, because query values are strings.

**7. How do you create a custom pipe?**
Write a class that implements `PipeTransform`. In `transform()`, return the new value or throw an exception.

**8. What is an exception filter?**
A class with `@Catch()` that handles errors and controls the error response.

**9. What happens when you throw a normal `Error`?**
NestJS sends `500` with "Internal server error". Your message is logged but not sent to the client.

**10. How do you use one error format for the whole app?**
Create a filter with `@Catch()` and register it globally with `APP_FILTER`.

**11. What is the difference between 401 and 403?**
`401` means not logged in. `403` means logged in, but not allowed.

[⬆ Topics](#topics)
