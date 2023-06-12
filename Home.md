ES6

let name ="hi"
let age =32

//옛날방식
let person = { name : name , age : age } => 변수와 키값 다를때는 이거 사용
//ES6
let person = {name, age} => 변수 이름과 키값이 같을때만 사용 가능

---------------------------------------------------------------------------------

let fruit ={  name : banana , color : yellow }
객체 값을 꺼내서 변수에 넣고 싶을때 
let name = fruit.name
let color = fruit.color

//ES6
let{name, color}=fruit  => 변수이름과 키값 같을때 사용.

--------------------------------------------------------------------------------------

문장하고 변수 이어 줄때 이전에는 , 나 + 로 하나하나 이어줘야 했음 귀찮아서
`${변수명}`  전체 문장을 백틱 안에 넣고 변수에만 ${} 이렇게 표기 해주게 함. 

-------------------------------------------------------------------------------------
 
배열

let num =[1,2,3]

//옛날 방식
let a = num[0]
let b = num[1]
let c = num[2]

## ES6
let [a,b,c]= num

//a만 필요한경우 b,c는 필요없어
let [a,...rest] =num
console.log(a) => 1
console.log(rest) => 2,3  (a를 뺀 나머지)
//객체의 경우
let student={
     name: "hi",
     age:18,
     cute : true,
     }

let {name,...rest(주고싶은 이름 주면 됌} = student

=>name은 변수로 빠지고 나머지는 객체로 남아있음

-----------------------------------------------------------------
let a =[1,2]
let b =[3,4]
let c =[5,6]

let result =[...a,...b,...c]
console.log(result)
=>[1,2,3,4,5,6]