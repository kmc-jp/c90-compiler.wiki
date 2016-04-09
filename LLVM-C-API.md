# [Module](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html)
## `LLVMModuleRef`
- LLVMモジュール全体の情報を管理する。
  - LLVMが管理するグローバル変数・関数やシンボルテーブルの情報を含む。
- LLVMを使うときはまず最初にこのオブジェクトが必要。
- [`LLVMModuleCreateWithName`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga8cf6711b9359fb55d081bfc5e664370c) で作って
  [`LLVMDisposeModule`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga4acadb366d5ff0405371508ca741a5bf) で破棄する。

# [Type](http://llvm.org/docs/doxygen/html/group__LLVMCCoreType.html)
## `LLVMTypeRef`
- 型情報を持つ。
- [Integer Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeInt.html)
  - 整数型
    - 型ではサイズだけを規定し、 `signed` / `unsigned` は演算時に指定する。
- [Floating Point Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeFloat.html)
  - 浮動小数点数型
- [Function Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeFunction.html)
  - 関数型
    - `IsVarArg` は可変長かどうかを表す。
- [Structure Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeStruct.html)
  - 構造体型
    - `Packed` はパディングのないアラインメントが `1` の構造体。
- [Sequential Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeSequential.html)
  - 配列型
  - ポインタ型
    - `AddressSpace` は基本 `0` 。
  - ベクトル型
    - SIMDとかするやつ。
- [Other Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeOther.html)
  - ボイド型、ラベル型など

# [Basic Block](http://llvm.org/docs/doxygen/html/group__LLVMCCoreValueBasicBlock.html)
## `LLVMBasicBlockRef`
- 条件分岐とかループとかジャンプのない一直線の命令列を表す。
  - 関数呼び出しはジャンプには入らない。
    - [`LLVMBuildCall`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html#ga2eaa41a9101a4eec7654c437574ed7ae) で命令追加できる。
  - 任意の Basic Block は関数に属する。
- Basic Block には Instruction Builder を用いて命令を追加する。
- `LLVMValueRef` と型の互換性がある。
  - [`LLVMBasicBlockAsValue`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreValueBasicBlock.html#ga444a4024b92a990e9ab311c336e74633) と
    [`LLVMValueAsBasicBlock`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreValueBasicBlock.html#ga339307355e5bb84d6a110139dada75c9) で相互変換できる。

# [Instruction Builders](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html)
## `LLVMBuilderRef`
- Basic Block に命令を追加する Builder を表す。
  - Basic Block 中のどこに命令を挿入するかを表すポインタでしかないようなので、全体で1つあれば十分そう。
- [`LLVMCreateBuilder`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html#gaceec9933fd90a94ea5ebb40eedf6136d) で作って
  [`LLVMDisposeBuilder`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html#ga6a5d81384ff5da713e7bc5461924ed87)で破棄する。