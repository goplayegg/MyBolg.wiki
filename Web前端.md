## async
解决回调地狱
async表示函数里有异步操作，await表示紧跟在后面的表达式需要等待结果
返回值是 Promise
async函数内部return语句返回的值，会成为then方法回调函数的参数。
```js
async function f() {
  return 'hello world';
}
f().then(v => console.log(v))
// "hello world"
```

async函数内部抛出错误，会导致返回的 Promise 对象变为reject状态。抛出的错误对象会被catch方法回调函数接收到。
```js
async function f() {
  throw new Error('出错了');
}

f().then(
  v => console.log('resolve', v),
  e => console.log('reject', e)
)
//reject Error: 出错了
```

如果await后面的异步操作出错，那么等同于async函数返回的 Promise 对象被reject。
```js
async function f() {
  await new Promise(function (resolve, reject) {
    throw new Error('出错了');
  });
}
f()
.then(v => console.log(v))
.catch(e => console.log(e))
// Error：出错了

```

await，只能在async函数里使用
let value = await promise
await字面上使得JavaScript等待，直到promise处理完成

#### 跟c++ std::async一起理解
* std::future<T> fut = std::async(fun, param);
写完后fun就开始异步执行，fut.get()会在当前线程等它执行完拿结果
* js async关键字只是直接放在了函数签名，调用那就是异步，返回的promiss的then可以像任务一样拿结果去处理
await是在async函数里等其他promiss完成后继续下面执行用的 跟fut.get类似