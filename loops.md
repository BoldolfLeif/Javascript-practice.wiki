for(var num = 0; num < 15; num++){ //num is 0 to start and keep looping until larger than 15
    console.log(num);
}

//myanswer num = 16

for(var i = 1; i < 10; i+=2){ // i = 1 and increase by 2 until larger than 10
    if(i % 3 == 0){
        console.log(i);
    }
}

//myanswer i = 11 

for(var j = 1; j <= 15; j++){
    if(j % 2 == 0){
        j+=2;
    }
    else if(j % 3 == 0){
        j++;
    }
    console.log(j);
}

//myanswer j=17


---------
var new_stack = 0

var stack = function() { //this is creating a stack the is function()
    this.count = 0; // within the function there is a count, which at this moment is 0
    this.storage = {} //within this function there is a storage that is an empty variable 
}

this.push = function(value){
    this.storage[this.count] = value; // this is adding an array to storage which will add anything count makes
    this.count++; //count will go up in increments of 1
}

this.pop = function() { //this will remove any value within function
    if (this.count === 0){ //if count equals 0 then the program will return count as undefined
        return undefined;
    }

    this.count--; //when pop removes something it will do it in increments of 1
    var result = this.storage [this.count]; //pop will remove the first value within this.storage which is holding count
    delete this.storage [this.count];
    return result;
}
this.size= function() {
    return this.count;
}
this.peek = function() {
    return this.storage[this.count - 1];
}

var myStack = new_Stack();
myStack.push(1);
myStack.push(2);
console.log (myStack.peek());
console.log (myStack.pop());
console.log (myStack.peek());




/*
var Letters = [];

var word = "wolf"

var reverse = "";

for (var i = 0; i < word.length; i++){ //i will be 0, when i is greater than word (wolf  i.e. 4) stop loop.
    Letters.push(word[i]);  //each loop push the last letter to [] making an array
}

for (var i = 0; i < word.length; i++){ 
    reverse += Letters.pop(); //each loop remove the last letter in ()
    console.log (reverse)
}


/*

var Letters = [];

var word = "racecar"

var reverse = "";

for (var i = 0; i < word.length; i++){ //i will be 0, when i is greater than word (racecar i.e. 7) stop loop.
    Letters.push(word[i]);  //each loop push the last letter to [] making an array
}

for (var i = 0; i < word.length; i++){ 
    reverse += Letters.pop(); //each loop remove the last letter in ()
    console.log (reverse)
}
if (reverse === word) {
    console.log(word + "is a palindrome");
}
else {
    console.log(word + "is not a palindrome")
}
*/
