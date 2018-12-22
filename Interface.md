```

interface PersonI {
    name: string;
    age?: number;
    [propName: string]: any;
    greetShit(lastname: string): void
}

function greetShit(person: PersonI) {
    console.log(`Hello, ${person.name}`)
}

function changeName(person: PersonI) {
    person.name = "Anna"
}

const persons: PersonI = {
    name: 'Justin',
    age: 22,
    hobbies: ['gaming', 'reading', 'singing'],
    greetShit(lastname: string) {
        console.log(`Hi, ${this.name} ${lastname}`)
    }
}

// greetShit({name: 'max', age: 32});
changeName(persons)
greetShit(persons);
persons.greetShit("lazaro")

class Persons implements PersonI {
    name: string;
    lastName: string;
    greetShit(lastname: string) {
        console.log(`Hi, ${this.name} ${lastname}`)
    }
}

const myPersons = new Persons;
myPersons.name = "Maxilian"
myPersons.lastName = 'lazaro';
greetShit(myPersons)
myPersons.greetShit(myPersons.lastName)



// Function Types
interface IDoubleValueFunc {
    (number1: number, number2: number): number
}

let myDoubleFunction: IDoubleValueFunc;
myDoubleFunction = function(value1: number, value2: number) {
    return (value1 + value2) * 2
}

console.log(myDoubleFunction(2, 4))

// Interface Inheritance
interface IAgedPerson extends PersonI {
    age: number;

}

const oldPerson: IAgedPerson = {
    age: 27,
    name: 'Justin',
    greetShit(lastname: string) {
        console.log(`hi, ${this.name} ${lastname}`)
    }
}

console.log(oldPerson); 
```