Types:
```
Type
|---PrimType
|   |---BooleanType
|   |---ByteType
|   |---CharType
|   |---ShortType
|   |---IntType
|   |---LongType
|   |---FloatType
|   |---DoubleType
|---RefLikeType
|   |---AnySubType
|   |---ArrayType
|   |---RefType
|   |---NullType
|---VoidType
|---UnknownType
```
```
Constant
|---NumericConstant
|   |--- ArithmeticConstant
|   |    |--- IntConstant
|   |    |--- LongConstant
|   |--- RealConstant
|   |    |--- DoubleConstant
|   |    |--- FloatConstant
|---StringConstant
|---ClassConstant
|---NullConstant
|---MethodHandle
```
```
Expr
|---BinopExpr
|---CastExpr
|---InstanceOfExpr
|---InvokeExpr
|   |---InstanceInvokeEpxr
|   |    |--- SpecialInvokeExpr
|   |    |--- InterfaceInvokeExpr
|   |    |--- VirtualInvokeExpr
|   |---StaticInvokeEpxr
|   |---DynamicInvokeEpxr
|---NewExpr
|---NewArrayExpr
|---NewMultiArrayExpr
|---UnopExpr
|   |---LengthExpr
|   |---NegExpr
