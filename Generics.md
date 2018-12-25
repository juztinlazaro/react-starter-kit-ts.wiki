```
// SIMPLE GENERIC
function echo(data: any) {
  return data;
}

console.log(echo('max'));
console.log(echo(27));
console.log(echo({ name: 'Max', age: 27 }));

// Better Generic
function betterEcho<T>(data: T) {
  return data;
}

console.log(betterEcho('max'));
console.log(betterEcho<number>(2));
console.log(betterEcho({ name: 'Max', age: 27 }));

// Built-in Generics
const testResult: Array<number> = [1.92, 2.33];
testResult.push(-2.99);
testResult.push(2);

// Array
function printAll<T>(args: T[]) {
  args.forEach(element => console.log(element));
}

printAll<string>(['Apply', 'Banana']);

// Generic Types
const echo2: <T>(data: T) => T = betterEcho;
console.log(echo2<string>('something'));

/*
 Generic class
 extends<....> = contraints
*/
class SimpleMath<T extends number | string, U extends number | string> {
  baseValue: T;
  multiplyValue: U;
  calculate(): number {
    return +this.baseValue * +this.multiplyValue;
  }
}

const simpleMath = new SimpleMath<string, number>();
simpleMath.baseValue = '10';
simpleMath.multiplyValue = 20;
console.log(simpleMath.calculate());

```