LLVMModuleRef: なんか全部を統括するやつ（という認識）。最初にLLVMModuleCreateWithNameを適当な名前で呼ぶことでオブジェクトを生成して、それ以後これを引き回す。

    LLVMModuleRef LLVMModuleCreateWithName (const char *ModuleID)

LLVMTypeRef: 型情報を持つ。32bit int型なら
LLVMTypeRef int_type = LLVMInt32Type();
と得られる（基本的な方は同様）
関数の型は

    LLVMTypeRef LLVMFunctionType (LLVMTypeRef ReturnType, LLVMTypeRef *ParamTypes, unsigned ParamCount, LLVMBool IsVarArg)

で作れる(第一引数が戻り値の型、第二引数が引数の型のリスト、第三引数が引数の数、第四引数は可変長かどうか（？）)
複合型とかの他の型についても多分http://llvm.org/doxygen/group__LLVMCCoreType.htmlの各Modulesを眺めるとわかりそう

BasicBlock: 条件分岐とかループとかジャンプのない一直線のプログラム（関数呼び出しはジャンプには入らない（LLVMBuildCallで命令追加できる）)

Builder: 指定した場所に命令を追加する