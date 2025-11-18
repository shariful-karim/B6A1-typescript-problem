<!--Interview Questions - Blog Task  -->


------------------- interface ও type মধ্যে  পার্থক্য কী কী?----------------


ইন্টারফেস মূলত অবজেক্টের জন্য ব্যবহৃত হয়, আর টাইপ সব ধরণের ডেটার জন্য ব্যবহার হতে পারে।
উদাহরণ:  

interface Person {
  name: string;
  age: number;
}

const person1: Person = {
  name: "Rahim",
  age: 30,
};


type ID = number | string;

let userId: ID;
userId = 123; 
userId = "abc123"; 

ইন্টারফেস এক্সটেন্ড বা একত্রিত করা সহজ, যেখানে আপনি অন্য ইন্টারফেস থেকে বৈশিষ্ট্য নিতে পারেন।

উদাহরণ: 

interface Person {
  name: string;
}

interface Employee extends Person {
  employeeId: number;
}

const emp1: Employee = {
  name: "Karim",
  employeeId: 101
};







টাইপ কেবল মান বা ইউনিয়ন/ইউটার্ন টাইপের জন্য ব্যবহার হয়, যেমন অ্যারে, ইউনিয়ন ইত্যাদি।

উদাহরণ:  

type Status = "success" | "error" | "pending";

function getStatus(status: Status) {
  console.log(status);
}


ইন্টারফেস ডেক্লারেশন ডেটা গঠন করতে ব্যবহৃত হয়, বিশেষ করে ক্লাসের সাথে কাজ করতে সুবিধাজনক।

উদাহরণ: 

interface Animal {
  makeSound(): void;
}

class Dog implements Animal {
  makeSound() {
    console.log("Meaw");
  }
}

টাইপ আপনি অজস্র ধরণের মানের জন্য ব্যবহার করতে পারেন, যেমন ইউনিয়ন, ইন্টারসেকশন, টিউপল ইত্যাদি।







-----------------------------keyof কীওয়ার্ডের ব্যবহার------------------------


keyof টাইপস্ক্রিপ্টে একটি কীওয়ার্ড (keyword), যা অবজেক্টের সব প্রপার্টির নামগুলোকে ধরতে ব্যবহার হয়। এর মাধ্যমে আপনি জানতে পারেন, কোনও অবজেক্টের কোন কোন প্রপার্টি আছে, এবং সেই প্রপার্টির নামগুলোকে টাইপ হিসেবে পাবেন।


উদাহরণ:

const person = {
  name: "Rifat",
  age: ৩০,
  address: "Dhaka"
};

type PersonKeys = keyof typeof person;











