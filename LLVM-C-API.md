# [Module](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html)
## LLVMModuleRef
- LLVMモジュール全体の情報を管理する。
  - LLVMが管理するグローバル変数・関数やシンボルテーブルの情報を含む。
- LLVMを使うときはまず最初にこのオブジェクトが必要。
- [LLVMModuleCreateWithName](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga8cf6711b9359fb55d081bfc5e664370c) で作って
  [LLVMDisposeModule](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga4acadb366d5ff0405371508ca741a5bf) で破棄する。

LLVMTypeRef: 型情報を持つ。32bit int型なら
LLVMTypeRef int_type = LLVMInt32Type();
と得られる（基本的な方は同様）
関数の型は

    LLVMTypeRef LLVMFunctionType (LLVMTypeRef ReturnType, LLVMTypeRef *ParamTypes, unsigned ParamCount, LLVMBool IsVarArg)

で作れる(第一引数が戻り値の型、第二引数が引数の型のリスト、第三引数が引数の数、第四引数は可変長かどうか（？）)
複合型とかの他の型についても多分http://llvm.org/doxygen/group__LLVMCCoreType.htmlの各Modulesを眺めるとわかりそう

BasicBlock: 条件分岐とかループとかジャンプのない一直線のプログラム（関数呼び出しはジャンプには入らない（LLVMBuildCallで命令追加できる）)

Builder: 指定した場所に命令を追加する