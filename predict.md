Welcome to the Javascript-practice wiki! - you need 1 VSC or some alternative - Visual Studio code

function greeting(){
        return "Hello";
        console.log("World");
    }
    var word = greeting();
    console.log(word);
//should only be Hello as return is used stopping anymore of the function

function add(num1, num2){
        console.log("Summing Numbers!");
        console.log("num1 is: " + num1);
        console.log("num2 is: " + num2);
        var sum = num1 + num2;
        return sum;
    }
    var result1 = add(3,5);
    var result2 = add(4,7);
    console.log(result1); //8
    console.log(result2); //11
//so this runs twice
    //first run should say summing numbers - num1 is 3 - num2 is 5
    //second run should say summing numbers - num1 is 4 - num2 is 7

function highFive(num){
         for(var i=0; i<num; i++){
             if(i == 5){
                 console.log("High Five!");
             }
             else{
                 console.log(i);
             }
         }
}
//num is missing causing counter to not run. there is no answer 
