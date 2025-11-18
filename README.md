# Differences between `interfaces` and `types` in TypeScript:

**TypeScript এ `interface` আর `type` দুটোই ব্যবহৃত হয় structure, shape, or type rules define করার জন্য। কিন্তু `interfaces` এবং `types` এর মধ্যে কিছু গুরুত্বপূর্ণ পার্থক্য রয়েছে, সেই পার্থক্য গুলো উদাহরণ সহ আলোচনা করি,**

**1. সিনট্যাক্সের পার্থক্য**

- interface ডিক্লেয়ার করতে `interface` কীওয়ার্ড ব্যবহার করা হয়।

- type ডিক্লেয়ার করতে `type` কীওয়ার্ড ব্যবহার করা হয়।

```ts
// interface দিয়ে object এর structure
interface PersonInterface {
  name: string;
  age: number;
}

// type দিয়ে object এর structure
type PersonType = {
  name: string;
  age: number;
};

// উভয় ক্ষেত্রে একই রকম ভাবে ব্যবহার করা যায়
const person1: PersonInterface = { name: "John", age: 30 };
const person2: PersonType = { name: "Jane", age: 25 };
```

**2. Extend: করার সুবিধা, এটা হলো সবচেয়ে বড় পার্থক্যগুলোর একটি।**

- Interface সহজে extend করা যায়। `interface` `extends` কীওয়ার্ড ব্যবহার করে অন্য একটি interface কে এক্সটেন্ড (বর্ধিত) করে। interface এর জন্য `extends` কীওয়ার্ড ব্যবহার করা হয়।

**উদাহরণঃ**

```ts
interface Person {
  name: string;
  age: number;
}

interface Employee extends Person {
  salary: number;
}

const employee1: Employee = { name: "Hamza", age: 25, salary: 500 };
```

- Type এর ক্ষেত্রেও এক্সটেন্ড করা যায়, কিন্তু syntax একটু ভিন্ন। type এর জন্য `&` (ইন্টারসেকশন) অপারেটর ব্যবহার করে অন্য type এর সাথে এক্সটেন্ড (বর্ধিত) করা হয়।

**উদাহরণঃ**

```ts
type Person = {
  name: string;
  age: number;
};

type Employee = Person & {
  salary: number;
};

const employee1: Employee = { name: "Hamza", age: 25, salary: 500 };
```

**3. Declaration Merging: একই নামের একাধিক**

- interface: একই নামের একাধিক `interface` ঘোষণা করলে, TypeScript সেগুলোকে স্বয়ংক্রিয়ভাবে একত্রিত (merge) করে একটি একক কাঠামো তৈরি করে।

**উদাহরণঃ**

```ts
interface Person {
  name: string;
}

// একই নামের interface আবার declare করা হলো
interface Person {
  age: number;
}

const user: Person = {
  name: "রানা",
  age: 30,
};
```

- type: একই নামের একাধিক `type` ঘোষণা করা যায় না। যদি এটি করা হয়, তাহলে TypeScript একটি error দেখাবে।

**উদাহরণঃ**

```ts
type User = {
  name: string;
};

type User = {
  age: number;
}; // Error: Duplicate identifier
```

**4. Primitives, Union, এবং Tuple Types**

- `type` Primitive (যেমন `string`, `number`), ইউনিয়ন (`Union`) এবং টাপল (`Tuple`) সহ প্রায় সবকিছু বর্ণনা করতে পারে, যা `interface` পারে না।

**উদাহরণঃ**

```ts
type ID = string | number;
const userID: ID = 123;

type Name = [string, number];
const UserInfo: Name = ["Hamza", 25];
```

# Explain the difference between `any`, `unknown`, and `never` types in TypeScript

**1. `any`**
এটি TypeScript এর সবচেয়ে flexible এবং একইসাথে কম নিরাপদ টাইপ।

- **এর অর্থ:** যখন একটি ভেরিয়েবলের টাইপ `any` হিসেবে সেট করা হয়, তখন TypeScript সেই ভেরিয়েবলের ওপর টাইপ চেকিং বন্ধ করে দেয়। TypeScript কিছুই চেক করবে না।
- **কেন ব্যবহার হয়:** যখন আমরা নিশ্চিত নই যে ডেটার টাইপ কী হবে, অথবা যখন আমরা এমন জাভাস্ক্রিপ্ট লাইব্রেরি ব্যবহার করছেন যেখানে টাইপ ইনফরমেশন নেই।
- `any` টাইপ ব্যবহার করলে আমরা সেই ভেরিয়েবলের ওপর যেকোনো কিছু করতে পারবো, কোন মেথড কল করা, যেকোনো প্রপার্টি access করা, compile টাইমে কোনো error দেখাবে না। error টি রানটাইমে আসতে পারে।
- `any` ব্যবহার করা মানে আপনি TypeScript এর কোন সুবিধা নিতে পারবোনা।

**উদাহরণঃ**

```ts
let value: any;

value = "hello";
value.toFixed(); // এটি compile টাইমে error দেখাবে না, কিন্তু রানটাইমে error দেখাবে।  কারণ value এর টাইপ string এবং string এর উপর toFixed() কল করা যাবে না।

value = 123;
value = true;
```

**2. `unknown`**

- **এর অর্থ:** এই ভেরিয়েবলের টাইপ আমাদের কাছে অজানা, কিন্তু ব্যবহারের আগে এর টাইপ কী হবে তা আমাদের অবশ্যই check করতে হবে।
- **কেন ব্যবহার হয়:** যখন আমরা নিশ্চিত নই যে ডেটার টাইপ কী হবে (যেমন: API থেকে ডেটা আসছে), কিন্তু আমরা নিরাপত্তার সঙ্গে সেটি ব্যবহার করতে চাই।

**উদাহরণঃ**

```ts
let data: unknown;

data = 10;
data = "hello";
data = { x: 1 };

data.toUpperCase(); // error দিবে
```

**কেন error?**
কারণ TypeScript জানে না data আসলে কী।
তাই `unknown` value ব্যবহার করতে চাইলে আগে type-check করতে হবে।

```ts
if (typeof data === "string") {
  console.log(data.toUpperCase()); // এখন OK
}
```

**3. `never`**
`never` টাইপ represent করে এমন value যে কখনো exist করবে না। যেখানে কোনো কিছু return হওয়ার কথা না, বা impossible state, সেখানে `never` ব্যবহার হয়।

**উদাহরণ 1: ফাংশন কখনো return করবে না**

```ts
function throwError(): never {
  throw new Error("Something went wrong");
}
```

এখানে function কখনো return করবে না, তাই return টাইপ `never`।

**উদাহরণ 2: infinite loop**

```ts
function endlessLoop(): never {
  while (true) {
    // এই লুপ কখনোই শেষ হবে না
  }
}
```
