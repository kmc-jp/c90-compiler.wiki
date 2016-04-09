# [Module](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html)
## LLVMModuleRef
- LLVMモジュール全体の情報を管理する。
  - LLVMが管理するグローバル変数・関数やシンボルテーブルの情報を含む。
- LLVMを使うときはまず最初にこのオブジェクトが必要。
- [LLVMModuleCreateWithName](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga8cf6711b9359fb55d081bfc5e664370c) で作って
  [LLVMDisposeModule](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga4acadb366d5ff0405371508ca741a5bf) で破棄する。

# [Type](http://llvm.org/docs/doxygen/html/group__LLVMCCoreType.html)
## LLVMTypeRef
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

BasicBlock: 条件分岐とかループとかジャンプのない一直線のプログラム（関数呼び出しはジャンプには入らない（LLVMBuildCallで命令追加できる）)

Builder: 指定した場所に命令を追加する