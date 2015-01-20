# 終端記号
* \#Integer
* \#BinaryInteger
* \#OctalInteger
* \#HexInteger
* \#Long
* \#BinaryLong
* \#OctalLong
* \#HexLong
* \#Float
* \#HexFloat
* \#Double
* \#HexDouble
* \#Decimal
* \#Character
* \#String
* \#RegularExp
* \#Null
* \#True
* \#False
* \#This
* \#Super
* \#Name
* \#Empty //空文など


# 配列とハッシュ
* \#Array(Expr*)
* \#Hash(KeyValue*)
* \#KeyValue(Key, Expr)

# String Interpolation
* \#TemplateString(Expr*)
```
"a + b = ${a + b}."

=> #TemplateString(
     #String("a + b = "),
     #Add(...),
     #String(".")
   )
```

# 型
* \#Type(List\<Type\>, Name, List\<Annotation\>)<br>
配列、ポインタ等はジェネリック型としてパースし、NameをArrayやPointerにする
```
java.util.ArrayList<int[]>
=> #Field(
     #Field(
       #Name("java"),
       #Name("util")
     ),
     #Type(
       #List(
         #Type(
           #List(
             #Type(null, #Name("int"))
           ),
           #Name("Array")
         )
       ),
       #Name("ArrayList")
     )
   )
```
* \#AnyType(List\<Annotation\>, Type@UpperBound?, Type@LowerBound?)<br>
UpperBoundがnullでない場合その型か、そのサブクラス<br>
LowerBoundがnullでない場合その型か、その親クラス

* \#TypeParameter(List\<Annotation\>, Name, List\<Type@Bound\>)<br>
Listがnullでない場合、パラメータに制約が存在する<br>
List内の型をすべて継承・実装している型

# 汎用リスト
* \#List(Node*)

# 式
## 単項演算
* \#SuffixInc(Expr)
* \#SuffixDec(Expr)
* \#PrefixInc(Expr)
* \#PrefixDec(Expr)
* \#Plus(Expr)
* \#Minus(Expr)
* \#Spread

## 四則演算	
* \#Add(Expr, Expr)
* \#Sub(Expr, Expr)
* \#Mul(Expr, Expr)
* \#Div(Expr, Expr)
* \#IntDiv(Expr, Expr)
  整数の除算(区別がない場合は#Divでもよい)
* \#Mod(Expr, Expr)

## シフト演算
* \#LeftShift(Expr, Expr)
* \#RightShift(Expr, Expr)
* \#LogicalLeftShift(Expr, Expr)
* \#LogicalRightShift(Expr, Expr)

## 比較演算
* \#GreaterThan(Expr, Expr)
* \#GreaterThanEquals(Expr, Expr)
* \#LessThan(Expr, Expr)
* \#LessThanEquals(Expr, Expr)
* \#Equals(Expr, Expr)
* \#NotEquals(Expr, Expr)
* \#Compare(Expr, Expr)
  A <=> B で、B - A の符号を(-1, 0, 1)で返す演算
* \#InstanceOf(Expr, Type)
* \#HashIn(Name, Expr)
  a in { a: 0 } // => true

## ビット演算
* \#BitwiseAnd(Expr, Expr)
* \#BitwiseOr(Expr, Expr)
* \#BitwiseXor(Expr, Expr)
* \#BitwiseNot(Expr)

## 論理演算
* \#LogicalAnd(Expr, Expr)
* \#LogicalOr(Expr, Expr)
* \#LogicalXor(Expr, Expr)
* \#LogicalNot(Expr)

## 条件演算
* \#Conditional(Cond, Then, Else)
* \#NullCoalescing(Expr, Expr)
  Null合体演算子(C#) a ?? "" で、 a == null ? "" : a の意味

## 代入演算
* \#Assign(Expr, Expr)
* \#AssignAdd(Expr, Expr)
* \#AssignSub(Expr, Expr)
* \#AssignMul(Expr, Expr)
* \#AssignDiv(Expr, Expr)
* \#AssignMod(Expr, Expr)
* \#AssignLeftShift(Expr, Expr)
* \#AssignRightShift(Expr, Expr)
* \#AssignLogicalLeftShift(Expr, Expr)
* \#AssignLogicalRightShift(Expr, Expr)
* \#AssignBitwiseAnd(Expr, Expr)
* \#AssignBitwiseOr(Expr, Expr)
* \#AssignBitwiseXor(Expr, Expr)
* \#AssignLogicalAnd(Expr, Expr)
* \#AssignLogicalOr(Expr, Expr)
* \#AssignLogicalXor(Expr, Expr)
* \#MultipleAssign(List\<Name\>, List\<Expr\>)
  多重代入

## キャスト演算
* \#Cast(Type, Expr)

## カンマ演算
* \#Comma(Expr*)

## 結合演算
* \#Concat(Expr, Expr)

## フィールドアクセス
* \#Field(Recv, Name)
* \#NullConditional(Recv, Name)
  Null条件演算子(C#) recv.?name で、recv == null ? null : recv.name の意味

## インデックスアクセス
* \#Index(Recv, Expr)
* \#MultiIndex(Recv, List)

## メソッド参照
* \#MethodRef(Expr, Name, null, List\<Type@TypeArgs\>)
* \#MethodRef(Type, Name, null, List\<Type@TypeArgs\>) //staticメソッド
* \#MethodRef(Type, "new", null, List\<Type@TypeArgs\>) //コンストラクタ

# 関数呼び出し
* \#Apply(Expr, List\<Expr\>, List\<Type@TypeArgs\>)
* \#Method(Expr, Name, List\<Expr\>, List\<Type@TypeArgs\>)
* \#Method(Type, Name, List\<Expr\>, List\<Type@TypeArgs\>) // staticメソッド
* \#New(Type, List\<Expr\>)

a.b(c) という式をApply、Methodのどちらに取るかは言語による。

* \#SizeOf(Expr)
* \#SizeOf(Type)
* \#TypeOf(Expr)
* \#TypeOf(Type)

# 文
* \#If(Cond, Then, Else)
* \#While(Cond, Block, Else)
* \#For(Init, Cond, Incl, Block, Else)
* \#ForInRange(Name, Start, End, Step, Block, Else)
* \#Foreach(Name, Expr, Block, Else)
* \#DoWhile(Block, Cond)
* \#Return(Expr?)
* \#MultiReturn(List\<Expr\>)
* \#Break(Expr?)
* \#Yield(Expr?)
* \#Continue(Expr?)
* \#Redo(Expr?)
* \#Switch(Cond, List\<Case\>)
* \#Case(Cond, Block)
* \#Default(Block)
* \#Try(Block, List\<Cache\>, Else, Finally)
* \#Catch(Type?, Name, Block)
* \#Throw(Expr)
* \#Goto(Name)
* \#Label(Name, Block?)
* \#Assert(Expr@Assertion, Expr@Message?)

# 定義
* \#VarDeclStmt(List\<Annotation\>, Type, List\<VarDecl\>)
* \#VarDecl(Name, Expr@Initializer?)
* \#Parameter(List\<Annotation\>, Type, Name, Expr@Initializer?)
* \#Parameter(List\<Annotation\>, Type, Field, null) //Receiver Parameter
* \#VariadicParameter(List\<Annotation\>, Type, Name, Expr@Initializer?)
* \#FuncDecl(List\<Annotation\>, Type, Name, List\<Type@TypeParams\>, List\<Parameter@Parameters\>, List\<Type@Exceptions\>, Block)
* \#FuncDecl(List\<Annotation\>, Type, Name, List\<Type@TypeParams\>, List\<Name\>, List\<Type@Exceptions\>, Block)
* \#Class(List\<Annotation\>, Name, List\<Type@TypeParams\>, List\<Type@SuperClasses\>, List\<Type@Interfaces\>, Block)
* \#Annotation(Name, List\<Expr\>@Arguments)

Classのブロック直下の#VarDeclと#FuncDeclはメンバーとみなす
* 型のない言語では
  * \#FuncDecl(List\<Annotation\>, null, Name, null, List\<VarDecl@Parameters\>, null, Block)
* 無名関数
  * \#FuncDecl(null, null, Name, null, List\<VarDecl@Parameters\>, null, Block)
* パラメータとしてシンボル以外書けない言語では
  * \#FuncDecl(List\<Annotation\>, Type, Name, List\<Type@TypeParams\>, List\<Name\>, List\<Type@Exceptions\>, Block)