# TypeScript Basics (for NestJS)

## Topics

1. [Basic Types](#1-basic-types)
2. [any, unknown, never](#2-any-unknown-never)
3. [Functions](#3-functions)
4. [Objects](#4-objects)
5. [Type Alias](#5-type-alias)
6. [Interface](#6-interface)
7. [Interface vs Type](#7-interface-vs-type)
8. [Optional and Readonly](#8-optional-and-readonly)
9. [Union and Literal Types](#9-union-and-literal-types)
10. [Enum](#10-enum)
11. [Type Assertion (as)](#11-type-assertion-as)
12. [as const](#12-as-const)
13. [Async and Promise](#13-async-and-promise)
14. [Quick Revision](#14-quick-revision)

---

## 1. Basic Types

**What:** tell TypeScript what kind of value a variable holds.

```ts
const name: string = 'Sourav';
const age: number = 28;
const isActive: boolean = true;
const roles: string[] = ['admin', 'user'];
const point: [number, number] = [10, 20]; // tuple: fixed length and order
```

TypeScript can usually guess the type, so you don't need to write it every time.

```ts
const city = 'Delhi'; // already known as a string
```

**In NestJS:** always write types on DTO fields, method parameters and return values.

```ts
export class CreateUserDto {
  name: string;
  age: number;
  roles: string[];
}
```

[⬆ Topics](#topics)

---

## 2. any, unknown, never

| Type | Meaning | Use it? |
|---|---|---|
| `any` | Turns type checking off | Avoid |
| `unknown` | Can be anything, but check before using | Yes, for outside data |
| `never` | Can never have a value | For functions that always throw |

```ts
let a: any = 10;
a.toUpperCase(); // no error here, but crashes at runtime

let b: unknown = 10;
// b.toUpperCase(); // error: TypeScript protects you
```

**In NestJS:** an error in `catch` can be anything, so check it first.

```ts
try {
  await this.paymentService.pay(orderId);
} catch (error: unknown) {
  if (error instanceof Error) {
    this.logger.error(error.message);
  }
  throw error;
}
```

[⬆ Topics](#topics)

---

## 3. Functions

**What:** give types to the inputs and the output.

```ts
function add(a: number, b: number): number {
  return a + b;
}

const multiply = (a: number, b: number): number => a * b;
```

**Default and optional parameters:**

```ts
function greet(name: string, title?: string): string {
  return title ? `${title} ${name}` : name;
}

function getPage(page = 1, limit = 10): number {
  return (page - 1) * limit; // how many rows to skip
}
```

`void` means the function returns nothing useful.

**In NestJS:** every service method is a typed function.

```ts
@Injectable()
export class PriceService {
  getFinalPrice(price: number, discount = 0): number {
    return price - discount;
  }
}
```

[⬆ Topics](#topics)

---

## 4. Objects

**What:** describe which fields an object has.

```ts
const user: { id: number; name: string } = {
  id: 1,
  name: 'Sourav',
};
```

**Problem:** you would have to repeat this shape everywhere.
**Solution:** give it a name with a `type` or an `interface` (next two topics).

[⬆ Topics](#topics)

---

## 5. Type Alias

**What:** a name for any type.

```ts
type UserId = number;

type User = {
  id: UserId;
  name: string;
};

type PaymentMethod = 'card' | 'upi' | 'cash';
```

**Combine two types with `&`:**

```ts
type Timestamps = { createdAt: Date; updatedAt: Date };

type UserRecord = User & Timestamps; // has all the fields
```

**In NestJS:** good for small fixed sets of values and for service results.

```ts
type LoginResult = {
  accessToken: string;
  refreshToken: string;
};
```

[⬆ Topics](#topics)

---

## 6. Interface

**What:** a contract. It says what an object or class must have.

```ts
interface User {
  id: number;
  name: string;
}

interface Admin extends User {
  permissions: string[];
}
```

**In NestJS:** describe the data inside a JWT.

```ts
interface JwtPayload {
  sub: number; // user id
  email: string;
}

async validate(payload: JwtPayload) {
  return { userId: payload.sub, email: payload.email };
}
```

**A class can also follow an interface:**

```ts
interface PaymentGateway {
  pay(amount: number): Promise<string>;
}

class StripeGateway implements PaymentGateway {
  async pay(amount: number): Promise<string> {
    return `stripe paid ${amount}`;
  }
}

class RazorpayGateway implements PaymentGateway {
  async pay(amount: number): Promise<string> {
    return `razorpay paid ${amount}`;
  }
}
```

Both classes must have `pay()`, so you can swap one for the other.

**Remember:** interfaces are removed when the code compiles to JavaScript. So an interface cannot validate a request body. Use a class for DTOs.

[⬆ Topics](#topics)

---

## 7. Interface vs Type

| Need | Use |
|---|---|
| Shape of an object | Either one |
| Contract for a class | `interface` |
| Union like `'card' \| 'upi'` | `type` |
| Tuple, or a name for a basic type | `type` |
| Request body (DTO) | Neither, use a `class` |

**Easy rule:** `interface` for contracts and object shapes, `type` for everything else.

[⬆ Topics](#topics)

---

## 8. Optional and Readonly

**Optional `?`:** the field may be missing.
**Readonly:** the field cannot be reassigned after it is created.

```ts
interface User {
  readonly id: number;
  name: string;
  phone?: string;
}

const user: User = { id: 1, name: 'Sourav' }; // phone is not required

user.name = 'Rahul'; // ok
// user.id = 2;      // error: id is readonly
```

**Reading an optional field safely:**

```ts
const length = user.phone?.length;         // undefined if there is no phone
const phone = user.phone ?? 'Not provided'; // fallback value
```

**In NestJS - optional:** in an update, the client sends only the changed fields.

```ts
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  name?: string;
}
```

`?` is for TypeScript. `@IsOptional()` is for validation at runtime. You need both.

**In NestJS - readonly:** an injected service should never be replaced.

```ts
constructor(private readonly userService: UserService) {}
```

**Remember:** `readonly` is only checked by TypeScript. It does not lock the value at runtime.

[⬆ Topics](#topics)

---

## 9. Union and Literal Types

**Union `|`:** the value can be one of several types.
**Literal:** the value must be one exact value.

```ts
type Id = number | string;

type OrderStatus = 'pending' | 'paid' | 'cancelled';

let status: OrderStatus = 'pending';
// status = 'done'; // error: not allowed
```

**In NestJS:** a database search may find nothing, so `null` is part of the type.

```ts
async findUser(id: number): Promise<User> {
  const user: User | null = await this.userRepository.findOne({ where: { id } });

  if (!user) {
    throw new NotFoundException('User not found');
  }

  return user; // TypeScript now knows it is not null
}
```

[⬆ Topics](#topics)

---

## 10. Enum

**What:** a fixed set of named values.

```ts
enum Role {
  ADMIN = 'admin',
  USER = 'user',
}

const role: Role = Role.ADMIN; // 'admin'
```

**In NestJS:** the same enum works for validation, the database and guards.

```ts
export class CreateUserDto {
  @IsEnum(Role)
  role: Role;
}

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ type: 'enum', enum: Role, default: Role.USER })
  role: Role;
}

@Roles(Role.ADMIN) // your own custom decorator
@Delete(':id')
remove(@Param('id') id: string) {}
```

**Enum or union?** An enum exists at runtime, so `@IsEnum()` can use it. A union like `'admin' | 'user'` exists only in TypeScript.

**Tip:** give string values. Without them you get `0, 1, 2`, which is hard to read in the database.

[⬆ Topics](#topics)

---

## 11. Type Assertion (as)

**What:** tell TypeScript "trust me, this is that type".

```ts
const data: unknown = 'hello';
const message = data as string;
message.toUpperCase();
```

**Danger:** `as` does not convert or check the value.

```ts
const value: unknown = 100;
const text = value as string;
// text.toUpperCase(); // compiles, but crashes at runtime
```

**Safer way:** check the value instead.

```ts
if (typeof value === 'string') {
  value.toUpperCase(); // safe
}
```

**In NestJS:** environment variables have the type `string | undefined`.

```ts
// Not safe: the value may be missing
const badSecret = process.env.JWT_SECRET as string;

// Better: the app fails with a clear error if it is missing
const secret = this.configService.getOrThrow<string>('JWT_SECRET');
```

**Remember:** never use `as` to trust a request body or an external API response. Validate it.

[⬆ Topics](#topics)

---

## 12. as const

**What:** keep the exact values and make everything readonly.

```ts
const normal = { role: 'admin' };          // role: string
const fixed = { role: 'admin' } as const;  // role: 'admin'
```

**In NestJS:** useful for names that you must not mistype, such as queues and events.

```ts
export const QUEUES = {
  EMAIL: 'email',
  PAYMENT: 'payment',
} as const;

@Processor(QUEUES.EMAIL)
export class EmailProcessor {}
```

[⬆ Topics](#topics)

---

## 13. Async and Promise

**What:** `Promise<T>` means "a value of type `T` will come later". An `async` function always returns a Promise.

```ts
async function getName(): Promise<string> {
  return 'Sourav';
}

const userName = await getName(); // string
```

**In NestJS:** database and API calls are async.

```ts
@Injectable()
export class UserService {
  async findAll(): Promise<User[]> {
    return this.userRepository.find();
  }
}
```

**Run independent calls together, which is faster:**

```ts
const [user, orders] = await Promise.all([
  this.userService.findUser(id),
  this.orderService.findByUser(id),
]);
```

**Common mistake:** forgetting `await`. You then get a Promise, not the value.

```ts
const user = this.userService.findUser(id);
// user.name // error: user is a Promise
```

[⬆ Topics](#topics)

---

## 14. Quick Revision

| Topic | One line | NestJS use |
|---|---|---|
| `unknown` | Check before using | `catch` errors |
| Type alias | A name for any type | `'card' \| 'upi'` |
| Interface | A contract | `JwtPayload`, `PaymentGateway` |
| Optional `?` | May be missing | Update DTO |
| `readonly` | Cannot be reassigned | Injected services |
| Union | One of several types | `User \| null` |
| Enum | Fixed values, exists at runtime | `Role` with `@IsEnum()` |
| `as` | Trust me, no check | Use rarely |
| `as const` | Exact values | Queue and event names |
| `Promise<T>` | Value comes later | Database calls |

**Most important:** TypeScript types disappear at runtime. To validate real data, use a DTO class with `class-validator`.

[⬆ Topics](#topics)
