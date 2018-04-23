### Indentation, Spaces, Variables declaration, Brackets
```Javascript
function doSmth(b) {
    let a = 5;
    
    if (a !== b) {
        a = b;
    }
    return 0;
}
```

### File name
![](https://content.screencast.com/users/Dzmitry_Herasimov/folders/Jing/media/34e167a0-1694-43d8-97f2-c2bdc5dc9e4d/00000531.png)

* Commit message
* Class name
* Params validation

### Clean files!
```Javascript
mod(n) {
        this.variable %= n;
        return this;
    }

}

console.log(IntBuilder.random(10, 100));

let intBuilder = new IntBuilder(10); // 10;
intBuilder
    .plus(2, 3, 2)                     // 17;
    .minus(1, 2)                       // 14;
    .multiply(2)                       // 28;
    .divide(4)                         // 7;
    .mod(3)                            // 1;
    .get();                            // -> 1;
console.log(intBuilder.get());
```

## Quiz!
### 1
```Javascript
StringBuilder.prototype.plus = function(...n) {
    if(n.length > 0 && Array.from(n).every((element) => {return typeof(element) === "string"})) {
        StringBuilder.superclass.plus.call(this, ...n);
    }
    return this;
};
```
### 2
```Javascript

minus() {
    const arr = [...arguments];
        typeof this.result === 'string' ?
            this.result = this.result.substring(0, this.result.length - (arr[0] || 0)) :
            this.result = arr.reduce((sum, current) => sum - current, this.result);
    return this;
}
```
### 3
```Javascript

constructor(newInt){
    newInt = newInt || 0;
    super(newInt);
}
```
### 4
```Javascript

minus(...n){
    typeof(this.n) === "string" ? this.n = this.n.substr(0, this.n.length - n[0]) : this.n -= n.reduce(arraySum);
    return this;
};

divide(n) {
    typeof(this.n) === "string" ? this.n = this.n.substr(0, this.n.length - Math.floor(this.n.length / n)) : this.n = Math.floor( this.n / n);
    return this;
}
```
### 5
```Javascript

TypeBuilder.prototype.minus = function(...subtractedValues) {
    if (this.value.length) { ... }
}
```
### 6
```Javascript

function StringBuilder(str) {
    str ? TypeBuilder.call(this, str) : TypeBuilder.call(this, "");
}
```
### 7
```Javascript

StringBuilder.prototype.multiply = function (n) {
    this.n = new Array(n+1).join(this.n);
    return this;
};
```
### 8
```Javascript

Builder.prototype.plus = function () {
    if (arguments) {
        for (let i = 0; i < arguments.length; i++) {
            this.result += arguments[i];
        }
    }
    return this
};
```
### 9
```Javascript

module.exports = BaseClass;

function BaseClass(value){
    this.value = value;
}

BaseClass.prototype.plus = function(n){       
}

BaseClass.prototype.minus = function(n){       
}

BaseClass.prototype.multiply = function(n){       
}

BaseClass.prototype.divide = function(n){       
}

BaseClass.prototype.get = function(){
    return this.value;
}

BaseClass.prototype.valueOf = function(){
    return this.value;
}
```
### 10
```Javascript
 
StringBuilder.prototype.sub = function(from, n) {

    let array = new Array(n);
    for (let i = 0; i < n; i++) {
        array[i] = this.value[from + i];
    }
    return new this.constructor(array.join(""));
}
```
### 11
```Javascript

StringBuilder.prototype.plus = function(...str) {
    for (let key in str) {
        this.element = this.element.concat(arguments[key]);
    }
    return this;
}
```
### 12
```Javascript

function StringBuilder(int) {
    StringBuilder.superclass.constructor.call(this, int);
    if (this.int == undefined){ this.int = '';}
}
```
### 13
```Javascript

static random(from, to){
    if(arguments.length !== 2){
        return;
    }
    else return from + Math.floor((to - from) * Math.random());
  }
```
### 14
```Javascript

StringBuilder.prototype.remove = function(str) {
    var s = str + "@" + this.el.join('');
    var n = s.length;
    var m = str.length;
    var pi = Array(n).fill(0);
    for (var i = 1; i < n; i++){
        var j = pi[i - 1];
        while (j > 0 && (s[i] !== s[j])){
            j = pi[j - 1];
        }
        if (s[i] === s[j]) { j++; }
        pi[i] = j;
    }
    for (var i = 0; i < n; i++){
        if (pi[i] === m){
            if (pi[i - (m - 1)] !== -322) {
                for (var j = 0; j < m; j++) {
                    pi[i - j] = -322;
                }
            }
        }
    }
    var temp_str = [];
    for (var i = m + 1; i < n; i++){
        if (pi[i] !== -322) { temp_str +=s[i]; }
    }
    this.el = temp_str.split('');
    return this;
}
```
