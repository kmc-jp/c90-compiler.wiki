# APIの内容の調べ方
1. [LLVM-C Document](http://llvm.org/docs/doxygen/html/group__LLVMC.html) に行く。
2. そのAPIのソースコード上での定義を見に行く。
3. 実装で使われているLLVMの(C++の)APIの名前で再度検索する。
4. LLVM C++ APIの方は比較的ドキュメントが充実してるので、説明を読む。
5. 適宜 [LLVM Language Reference Manual](http://llvm.org/docs/LangRef.html) の当該項目を参考にする。

# [Module](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html)
## `LLVMModuleRef`
- LLVMモジュール全体の情報を管理する。
  - LLVMが管理するグローバル変数・関数やシンボルテーブルの情報を含む。
- LLVMを使うときはまず最初にこのオブジェクトが必要。
- [`LLVMModuleCreateWithName`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga8cf6711b9359fb55d081bfc5e664370c) で作って
  [`LLVMDisposeModule`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga4acadb366d5ff0405371508ca741a5bf) で破棄する。

## Register Functions
- [`LLVMAddFunction`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#ga12f35adec814eb1d3e9a2090b14f74f5)
  - モジュールに関数を登録する。
  - [`ExternalLinkage`](http://llvm.org/docs/doxygen/html/classllvm_1_1GlobalValue.html#aedfa75f0c85c4aa85b257f066fbea57c) で登録されるので注意。適宜 [`LLVMSetLinkage`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreValueConstantGlobals.html#gad232c5aeae9948d477420a41cc8f696b) する必要があるかもしれない。
- [`LLVMGetNamedFunction`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreModule.html#gac230af72a200c4fce34d0b53134569cd)
  - モジュールに登録された関数を名前で検索する。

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
    - 前方宣言で用いられるような、まだ定義されていない宣言のみの構造体を opaque であると言う。
      - opaque 構造体は [`LLVMStructCreateNamed`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeStruct.html#gaf3bed4d4b79664d613acf8b9dbfbccb7) で作る。
        実体が欲しくなったら [`LLVMStructSetBody`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeStruct.html#ga0969f946bdec1ddb160530e12097da3e) で設定する。
- [Sequential Types](http://llvm.org/docs/doxygen/html/group__LLVMCCoreTypeSequential.html)
  - 配列型
  - ポインタ型
    - `AddressSpace` は基本 `0` 。
    - `void *` はないので `i8 *` で代用する。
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

## Setting Builder Position
- [`LLVMPositionBuilderAtEnd`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html#gafa58ecb369fc661ff7e58c19c46053f0)
  - Basic Block の末尾に Instruction Builder をセットする。
    以降の Instruction Builder への操作はここで指定した Basic Block の末尾に追加されていく。
- [`LLVMPositionBuilderBefore`](http://llvm.org/docs/doxygen/html/group__LLVMCCoreInstructionBuilder.html#gaed4e5d25ea3f3a3554f3bc4a4e22155a)
  - 指定した命令の直前に Instruction Builder をセットする。
    以降の Instruction Builder への操作はここで指定した命令の直前に追加されていく。