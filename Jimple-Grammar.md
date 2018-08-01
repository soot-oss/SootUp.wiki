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
|   |---IntBinopExpr
|   |    |--- CmpExpr
|   |    |--- CmpgExpr
|   |    |--- CmplExpr
|   |    |--- ConditionExpr
|   |    |    |--- GeExpr
|   |    |    |--- GtExpr
|   |    |    |--- LeExpr
|   |    |    |--- LtExpr
|   |    |    |--- EqExpr
|   |    |    |--- NeExpr
|   |---FloatBinopExpr
|   |    |--- AddExpr
|   |    |--- SubExpr
|   |    |--- DivExpr
|   |    |--- MulExpr
|   |    |--- RemExpr
|   |---LongBinopExpr
|   |    |--- AndExpr
|   |    |--- OrExpr
|   |    |--- ShlExpr
|   |    |--- ShrExpr
|   |    |--- UshrExpr
|   |    |--- XorExpr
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
```
```
Stmt
|---IfStmt
|---GotoStmt
|---InvokeStmt
|---BreakPointStmt
|---ReturnStmt
|---ReturnVoidStmt
|---ThrowStmt
|---NopStmt
|---RetStmt
|---DefinitionStmt
|   |---AssignStmt
|   |---IdentityStmt
|---MonitorStmt
|   |---EnterMonitorStmt
|   |---ExitMonitorStmt
|---SwitchStmt
|   |---LookupSwitchStmt
|   |---TableSwitchStmt

