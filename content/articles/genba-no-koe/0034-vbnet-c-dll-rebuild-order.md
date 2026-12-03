---
series: 現場の声
no: 0034
title: 【VB.NET】「マスコンでリビルドして。そうすれば問題ないから」と言われた。VB.NETからC言語のDLLを参照している構成で、古いDLLを読ませない正しいリビルド手順と8つのハマりどころ
slug: vbnet-c-dll-rebuild-order
category: Visual Studio / VB.NET
technologies: [vb, c, visual-studio]
tags: [VB.NET, C言語, Visual Studio, DLL, DllImport, Declare, リビルド, ビルド順序, BadImageFormatException, MSBuild]
excerpt: VB.NETの画面からC言語で作ったDLLを呼んでいる現場で、「マスコンでリビルドして。そうすれば問題ないから」と言われた。そもそも「マスコン」とは何か、なぜリビルドで直るのか、C側→VB側の順に作り直す手順、古いDLL・x86/x64・関数名・呼び出し規約・型のズレなど8つのハマりどころをまとめました。
status: draft
created: 2026-12-03
---

# 【VB.NET】「マスコンでリビルドして。そうすれば問題ないから」と言われた。VB.NETからC言語のDLLを参照している構成で、古いDLLを読ませない正しいリビルド手順と8つのハマりどころ

## 現場の声

> VB.NET の画面から、C言語で書いた計算処理（DLL）を呼んでいる現場でした。
>
> C側のソースを直してビルドし、画面を動かしてみると、**結果が変わらない**。もう一度ビルドしても同じです。先輩に相談すると、返ってきたのは次の一言でした。
>
> **「マスコンでリビルドして。そうすれば問題ないから」**
>
> ……マスコン？ 何かの略だとは思うものの、聞き返しづらい雰囲気。しかも、VB側は C のファイルを「外部参照」しているだけで、どこを、どの順番でリビルドすればよいのかも分かりません。

**結論：VB.NET から C の DLL を呼ぶ構成では、Visual Studio は「C の DLL が変わったら VB 側も作り直す」ことを自動では分かってくれません。C 側を先にリビルドして DLL を作り直し、そのあと VB 側をリビルドして、新しい DLL が exe の横にコピーされたことを日時で確認します。「マスコン」は現場によって意味が違うので、作業の前に一言確認するのが安全です。**

この記事の流れは次のとおりです。

1. 「マスコン」が何を指すのかを確認する
2. なぜ「ビルド」ではダメで「リビルド」なら直るのかを理解する
3. C 側 → VB 側の順にリビルドする
4. 新しい DLL が読まれていることを確認する
5. それでも直らないときは、8つのハマりどころを順に疑う

## 「マスコン」とは何か。まず確認する

「マスコン」は正式な用語ではなく、**現場ごとの略語**です。開発現場でよく使われる意味は、おおむね次のどれかです。

| 想定される意味 | 具体的にやること | よくある現場 |
| --- | --- | --- |
| **マスター（正式）コンパイル** | 構成管理（Git / SVN）の最新ソースを取り直して、全体を一から作り直す | 結合テスト以降、成果物を正式に作る手順が決まっている現場 |
| **マスター構成（ソリューション全体）** | 自分のプロジェクトだけでなく、`.sln` 全体を「ソリューションのリビルド」する | プロジェクトが複数あり、親のソリューションをマスターと呼ぶ現場 |
| **マスター機（ビルド用マシン）** | 共有のビルド用 PC やサーバーでリビルドする | 自分の PC で作った DLL・exe を本番やテスト環境に入れてはいけない現場 |
| **構成マネージャー** | Visual Studio の「ビルド」→「構成マネージャー」で、Debug / Release、x86 / x64、ビルド対象を正しく選んでからリビルドする | 「構成（コンフィグ）」を縮めて呼んでいる現場 |

どれも「**全部を、正しい設定で、作り直す**」という点では同じですが、**どこで**・**どのソースで**作るかが違います。間違えると、次のような事故になります。

- 「ビルド用マシン」のつもりで言われたのに、自分の PC で作った DLL をテスト環境に置いてしまった
- 「最新ソースを取り直して」のつもりで言われたのに、自分の修正中のソースのままリビルドした
- ソリューション全体ではなく、VB のプロジェクトだけリビルドした（C 側の DLL は古いまま）

聞き返すときは、選択肢を付けて聞くと答えてもらいやすくなります。

> 「マスコンでのリビルドは、**① 自分の PC でソリューション全体をリビルド**でよいですか？ それとも **② ビルド用のマシンで正式ビルド**の手順がありますか？ 構成は **Release / x86** で合っていますか？」

迷ったら、①の「自分の PC でソリューション全体を、指定の構成でリビルド」が基本です。この記事も①を前提に進めます。

## 前提の構成

よくある構成を例にします。

```text
C:\src\Sales\
├─ Sales.sln
├─ CalcLib\                 ← C言語のプロジェクト（VC++ の DLL プロジェクト）
│   ├─ calc.c
│   ├─ calc.h
│   └─ CalcLib.vcxproj
├─ Release\                 ← C 側の出力（x86 = Win32 のとき）
│   └─ CalcLib.dll
└─ OrderEntry\              ← VB.NET の画面（Windows Forms）
    ├─ NativeMethods.vb     ← C の関数を Declare / DllImport で宣言
    ├─ OrderEntry.vbproj
    └─ bin\Release\
        ├─ OrderEntry.exe
        └─ CalcLib.dll      ← ★ exe はここ（exe と同じフォルダ）の DLL を読む
```

ポイントは、**VB 側は C の DLL を「参照の追加」で参照しているわけではない**ことです。C で作った普通の DLL（ネイティブ DLL）は .NET のアセンブリではないので、「参照の追加」をしようとしても「有効なアセンブリまたは COM コンポーネントであることを確認してください」と断られます。

そのため VB 側からは、**DLL の名前を文字列で書いて呼び出し**、DLL ファイル自体は**ビルド後イベントや「出力ディレクトリにコピー」で exe の横に置く**、という「外部参照」になっています。

C 側のコードはたとえば次のような形です。

```c
/* calc.h */
#ifndef CALC_H
#define CALC_H

#ifdef _WIN32
  #ifdef CALCLIB_EXPORTS
    #define CALC_API __declspec(dllexport)
  #else
    #define CALC_API __declspec(dllimport)
  #endif
  #define CALC_CALL __stdcall
#else
  #define CALC_API
  #define CALC_CALL
#endif

#ifdef __cplusplus
extern "C" {
#endif

/* 税込金額を計算する。rate は 10 なら 10% */
CALC_API int CALC_CALL CalcTaxIncluded(int amount, int rate);

#ifdef __cplusplus
}
#endif

#endif
```

```c
/* calc.c */
#include "calc.h"

CALC_API int CALC_CALL CalcTaxIncluded(int amount, int rate)
{
    return amount + (amount * rate) / 100;
}
```

VB 側の宣言は、`Declare` か `DllImport` のどちらかです。

```vb
' NativeMethods.vb（Declare 版）
Friend Module NativeMethods
    Friend Declare Function CalcTaxIncluded Lib "CalcLib.dll" _
        (ByVal amount As Integer, ByVal rate As Integer) As Integer
End Module
```

```vb
' NativeMethods.vb（DllImport 版）
Imports System.Runtime.InteropServices

Friend Module NativeMethods
    <DllImport("CalcLib.dll", CallingConvention:=CallingConvention.StdCall)>
    Friend Function CalcTaxIncluded(ByVal amount As Integer, ByVal rate As Integer) As Integer
    End Function
End Module
```

## なぜ「ビルド」ではダメで「リビルド」なら直るのか

「ビルド」と「リビルド」の違いは次のとおりです。

| 操作 | やること |
| --- | --- |
| ビルド | 変更があった（と Visual Studio が判断した）ものだけを作り直す |
| リビルド | いったんすべて削除（クリーン）してから、全部を作り直す |

VB → C の「外部参照」の構成では、ビルドで次のことが起きます。

1. VB のプロジェクトは、**C の DLL が変わったことを知らない**（プロジェクト参照がないので、依存関係が見えない）
2. VB 側のソースは変わっていないので、「ビルド」では VB 側が**最新扱いでスキップ**される
3. その結果、ビルド後のコピーも走らず、`bin\Release` には**古い CalcLib.dll が残ったまま**
4. 画面を動かすと、古い DLL の処理が動く → 「直したのに変わらない」

リビルドすると、VB 側もいったん消して作り直すので、コピーも必ず走ります。だから「リビルドすれば問題ない」と言われるわけです。

ただし、**リビルドでも順番が逆だと直りません**。VB 側のリビルドが C 側より先に終わると、C 側が新しい DLL を作る前に、古い DLL をコピーしてしまいます。Visual Studio はプロジェクトを並列でビルドするので、「ソリューションのリビルド」でも運次第で起きます。これがハマりどころ 1 です。

## 正しいリビルド手順

### 1. 今の成果物を退避する

失敗したときに戻せるよう、次のフォルダをまるごとコピーしておきます。

- VB 側の `bin\` と `obj\`
- C 側の出力フォルダ（`Release\` や `x64\Release\` など）の `CalcLib.dll`

### 2. 構成を現場の指定に合わせる

「ビルド」→「構成マネージャー」を開き、次を確認します。

- **アクティブソリューション構成**：Debug / Release（指定どおりか）
- **アクティブソリューションプラットフォーム**：x86 / x64（指定どおりか）
- 各プロジェクトの行で、**C 側と VB 側のプラットフォームが揃っているか**（C の x86 は「Win32」と表示されます）
- 「ビルド」列に、**C 側にもチェックが入っているか**（外れていると、ソリューションのリビルドで C 側が作られません）

### 3. ビルドの順番（依存関係）を設定する（最初の1回だけ）

ソリューションを右クリック →「プロジェクトの依存関係」を開き、プロジェクトに `OrderEntry` を選んで、**「依存先」の `CalcLib` にチェック**を入れます。

これで、ソリューションのリビルドで**必ず C 側が先に**作られます。「プロジェクトのビルド順序」タブで、`CalcLib` が `OrderEntry` より上にあることを確認しておきましょう。

この設定は `.sln` に保存されるので、**構成管理にコミットしてよいかはリーダーに確認**してから入れます。勝手に入れられない場合は、次の手順4で C 側を個別にリビルドすれば同じ結果になります。

### 4. C 側を先にリビルドする

ソリューションエクスプローラーで `CalcLib` を右クリック →「リビルド」。出力ウィンドウに次のように出れば成功です。

```text
========== すべてリビルド: 1 正常終了、0 失敗、0 スキップ ==========
```

エクスプローラーで C 側の出力フォルダを開き、`CalcLib.dll` の**更新日時が今の時刻になっている**ことを確認します。

### 5. ソリューション全体をリビルドする

「ビルド」→「ソリューションのリビルド」（Ctrl+Alt+F7 の割り当ての現場もあります）。

VB 側だけのリビルドでもよいのですが、「マスコン」と言われた以上は、**ソリューション全体**をやっておくのが無難です。

### 6. exe の横の DLL が新しくなったか確認する

`OrderEntry\bin\Release\CalcLib.dll` の更新日時・サイズが、**手順4で作った DLL と同じ**になっていることを確認します。PowerShell なら、ソリューション配下の同名 DLL を一覧にできます。

```powershell
Get-ChildItem C:\src\Sales -Recurse -Filter CalcLib.dll |
  Select-Object FullName, LastWriteTime, Length

# 中身まで同じかを確かめるならハッシュ
Get-ChildItem C:\src\Sales -Recurse -Filter CalcLib.dll |
  Get-FileHash | Select-Object Hash, Path
```

ハッシュが違う `CalcLib.dll` が複数あれば、どれかが古いままです。

### 7. 画面を動かして、C の関数を通る処理を1回確認する

直した処理を通る操作を1回だけ行い、結果が変わったことを確認します。変わらなければ、ハマりどころ 2（別の場所の古い DLL を読んでいる）を疑います。

### コマンドラインでやる場合（ビルド用マシンなど）

「Developer Command Prompt for VS」で、MSBuild を使うと手順を固定できます。

```bat
rem C 側を先にリビルド
msbuild CalcLib\CalcLib.vcxproj /t:Rebuild /p:Configuration=Release /p:Platform=Win32

rem ソリューション全体をリビルド
msbuild Sales.sln /t:Rebuild /p:Configuration=Release /p:Platform=x86
```

`Platform` の名前は、**プロジェクト単体では `Win32`、ソリューションでは `x86`** になっていることが多いので注意してください（構成マネージャーの表示に合わせます）。ビルド用マシンで手順が決まっている現場では、そちらのバッチを使います。

## ハマりどころ8つ

### 1. ソリューションのリビルドでも、VB 側が先に終わって古い DLL がコピーされる

**症状**：ソリューションのリビルドをしたのに、ときどき直らない。もう一度やると直る。

**原因**：VB 側から C 側への依存関係が設定されていないので、Visual Studio が並列でビルドし、C の DLL ができる前に VB 側のコピーが走っている。

**対処**：手順3の「プロジェクトの依存関係」を設定する。設定できない場合は、**C 側を個別にリビルド → ソリューションのリビルド**の2段階にする。

### 2. 別の場所にある古い DLL を読んでいる

**症状**：exe の横の DLL は新しいのに、動きが変わらない。

**原因**：Windows は DLL を決まった順番で探します。基本は**exe と同じフォルダ**が最初ですが、そこになければ `C:\Windows\System32` や環境変数 `PATH` のフォルダを探します。昔誰かが `System32` や共通フォルダに置いた古い `CalcLib.dll` が読まれていることがあります。`DllImport` に**フルパス**を書いている場合は、そのパスの DLL が読まれます。

**対処**：

- 実際に読まれている DLL を確認する。VB プロジェクトのプロパティ →「デバッグ」→**「ネイティブ コードのデバッグを有効にする」**にチェックを入れてデバッグ実行し、「デバッグ」→「ウィンドウ」→**「モジュール」**で `CalcLib.dll` のパスとタイムスタンプを見る（C の関数を一度呼んだあとに表示されます）
- 本番に近い環境なら、Sysinternals の Process Explorer で exe を選び、下のペインを DLL 表示にして確認する
- `DllImport` / `Declare` の DLL 名は、フルパスではなく**ファイル名だけ**にし、exe の横に置くのを原則にする

### 3. x86 / x64 が揃っていない（BadImageFormatException）

**症状**：C の関数を呼んだ瞬間に `System.BadImageFormatException`（「間違ったフォーマットのプログラムを読み込もうとしました。(HRESULT からの例外: 0x8007000B)」）。

**原因**：64ビットのプロセスから 32ビットの DLL（またはその逆）は読めません。VB 側が **AnyCPU** だと、64ビット Windows では 64ビットで動くことがあります。.NET Framework の exe では「**32 ビットを優先**」のチェックの有無で変わるので、PC によって動いたり動かなかったりします。

**対処**：

- 構成マネージャーで、**VB 側を x86（または x64）に固定**し、C 側（Win32 / x64）と揃える
- DLL が何ビットか分からないときは、Developer Command Prompt で確認する

```bat
dumpbin /headers CalcLib.dll | findstr machine
rem  14C machine (x86)  … 32ビット
rem 8664 machine (x64)  … 64ビット

corflags OrderEntry.exe
rem 32BITREQ / 32BITPREF が 1 なら 32ビットで動く
```

### 4. 関数が見つからない（EntryPointNotFoundException）

**症状**：`System.EntryPointNotFoundException`（「DLL 'CalcLib.dll' の 'CalcTaxIncluded' というエントリ ポイントが見つかりません」）。

**原因**：次のどれかです。

- C 側で関数名を変えた、または引数を追加したのに、VB の宣言を直していない
- C のファイルを **C++ としてコンパイル**していて（拡張子が `.cpp`、または「C++ コードとしてコンパイル」設定）、関数名が `?CalcTaxIncluded@@YGHHH@Z` のように変形（名前修飾）されている
- `__stdcall` の関数が 32ビットで `_CalcTaxIncluded@8` という名前で出ている（`Declare` / `DllImport` は通常この形も探してくれますが、手書きの `EntryPoint` 指定とずれると見つからない）
- `__declspec(dllexport)` か `.def` ファイルの指定が漏れて、そもそも公開されていない

**対処**：DLL が公開している関数名を確認し、VB の宣言と突き合わせる。

```bat
dumpbin /exports CalcLib.dll
```

C++ としてコンパイルしている場合は、ヘッダーに `extern "C"` を付けます（前提の構成の `calc.h` の形）。

### 5. 呼び出し規約がずれている（PInvokeStackImbalance / 戻り後に落ちる）

**症状**：デバッグ実行で「PInvokeStackImbalance が検出されました」というメッセージが出る。Release ではたまに値がおかしくなったり、関数から戻ったあとで落ちたりする。

**原因**：32ビット（x86）では、C 側の呼び出し規約（`__cdecl` か `__stdcall` か）と VB 側の宣言が一致している必要があります。VC++ の既定は **`__cdecl`**、VB の `Declare` と `DllImport` の既定は **`StdCall`**（Windows 標準）です。C 側で何も指定していないと、ずれます。

**対処**：どちらかに揃える。

- C 側に `__stdcall` を付ける（前提の構成の `CALC_CALL`）
- または VB 側を `DllImport` にして `CallingConvention:=CallingConvention.Cdecl` を指定する（`Declare` では Cdecl を指定できません）

x64 では呼び出し規約が1種類なので、このずれは表に出ません。**x64 で動いていたのに x86 にしたら落ちる**、というときはこれを疑います。

### 6. 型のサイズがずれている

**症状**：落ちはしないが、金額が桁違い、文字列が化ける、構造体の後ろの項目がずれる。

**原因**：C と VB で型の大きさが違うものがあります。特に間違えやすいのは次の表です。

| C 側 | VB 側 | 注意 |
| --- | --- | --- |
| `int` | `Integer` | どちらも 32ビット |
| `long` | `Integer` | **Windows の C の `long` は 32ビット**。VB の `Long`（64ビット）ではない |
| `long long` / `__int64` | `Long` | 64ビット |
| `short` | `Short` | 16ビット |
| `double` | `Double` | |
| `char *`（入力） | `String` | `CharSet.Ansi`（`Declare Ansi`）。日本語は Shift_JIS で渡る |
| `char *`（出力先のバッファ） | `StringBuilder` | 呼ぶ前に容量を確保（`New StringBuilder(256)`）し、サイズも引数で渡す |
| 構造体 | `Structure` ＋ `<StructLayout(LayoutKind.Sequential)>` | 項目の順番・型・`Pack` を C と揃える |

**対処**：C 側のヘッダーと VB 側の宣言を**並べて1行ずつ照合**する。構造体のサイズは、C 側で `sizeof` を出し、VB 側で `Marshal.SizeOf(GetType(構造体名))` を出して一致を確かめる（C 側のサイズの調べ方は「[変数のサイズを知りたいときは sizeof におまかせ](/articles/c-sizeof-variable-size/)」）。

### 7. DLL が使用中でリビルドに失敗する（LNK1104）

**症状**：C 側のリビルドで `LINK : fatal error LNK1104: ファイル 'CalcLib.dll' を開くことができません。` VB 側では「ファイル 'bin\Release\CalcLib.dll' にコピーできません。別のプロセスで使用されているため…」という警告・エラー。

**原因**：画面（exe）が起動したまま、またはデバッグ中で、DLL がつかまれている。共有フォルダの exe を別の人が起動している場合もあります。

**対処**：画面とデバッグを止めてからリビルドする。タスクマネージャーで `OrderEntry.exe` が残っていないか確認する。**このエラーを見落とすと、リビルドしたつもりで古い DLL が残ります**。出力ウィンドウの最後の行が「失敗 0」になっているかを必ず見ます。

### 8. Debug 版の DLL を混ぜて、他の PC で動かない（DllNotFoundException）

**症状**：自分の PC では動くのに、テスト環境やほかの人の PC で `System.DllNotFoundException`（「DLL 'CalcLib.dll' を読み込めません: 指定されたモジュールが見つかりません。」）。DLL は確かに exe の横にある。

**原因**：見つからないのは `CalcLib.dll` 本体ではなく、**それが必要とする DLL** のことがあります。Debug 構成でビルドした C の DLL は `VCRUNTIME140D.dll` / `ucrtbased.dll`（Debug 用ランタイム）を必要とし、これは Visual Studio を入れた PC にしかありません。Release 版でも、相手の PC に「Visual C++ 再頒布可能パッケージ」が入っていなければ同じことが起きます。

**対処**：

- テスト環境や本番に出すものは **Release 構成**でリビルドする（「マスコン」で構成を指定されるのはこのため）
- 必要な DLL を確認する

```bat
dumpbin /dependents CalcLib.dll
rem VCRUNTIME140D.dll や ucrtbased.dll が出たら Debug 版
```

## 手順まとめ

1. 「マスコン」が**どこで・どのソースで・どの構成で**のリビルドかを確認する
2. `bin\` `obj\` と C 側の DLL を退避する
3. 構成マネージャーで **Debug / Release と x86 / x64 を指定どおり**にし、C 側にもビルドのチェックを入れる
4. 「プロジェクトの依存関係」で **VB 側 → C 側**の依存を設定する（できなければ手順5を必ず個別に）
5. **C 側を先にリビルド**し、DLL の更新日時を確認する
6. **ソリューション全体をリビルド**する（出力の最後が「失敗 0」）
7. exe の横の DLL が、C 側で作った DLL と**同じ日時・ハッシュ**か確認する
8. 画面で C の関数を通る処理を1回動かし、結果が変わったことを確認する

## チェックリスト

- [ ] 「マスコン」が何を指すかを、言った人に確認した
- [ ] 構成（Debug / Release）とプラットフォーム（x86 / x64）を、指定どおりにした
- [ ] C 側と VB 側のプラットフォームが揃っている（AnyCPU のままにしていない）
- [ ] 構成マネージャーで、C 側のプロジェクトにもビルドのチェックが入っている
- [ ] C 側を先にリビルドした（または依存関係を設定した）
- [ ] 出力ウィンドウの最後が「失敗 0」で、LNK1104 やコピー失敗の警告が出ていない
- [ ] exe の横の DLL の更新日時が、C 側で作った DLL と同じ
- [ ] ソリューション配下・System32・PATH 上に、同名の古い DLL が残っていない
- [ ] C の関数の引数を変えた場合、VB の `Declare` / `DllImport` も直した
- [ ] テスト環境に出すものは Release 構成で作った

## まとめ

- 「マスコン」は現場ごとの略語です。**マスター（正式）コンパイル、ソリューション全体、ビルド用マシン、構成マネージャー**のどれかを指すことが多いので、作業前に選択肢を付けて確認しましょう。
- VB.NET から C の DLL を呼ぶ「外部参照」では、Visual Studio は **C の DLL が変わったことを VB 側に伝えてくれません**。だから「ビルド」では古い DLL が残り、「リビルド」で直ります。
- リビルドでも順番が逆なら直りません。**C 側 → VB 側**の順にし、できれば「プロジェクトの依存関係」で固定します。
- 最後は**exe の横の DLL の日時**を自分の目で確かめます。それでも直らなければ、別の場所の古い DLL、x86 / x64、関数名、呼び出し規約、型のずれを順に疑います。

VB.NET の画面が「リンクとして追加」で別フォルダのファイルを参照している構成は「[「リンクとして追加」された既存画面に子画面を足す](/articles/vbnet-linked-form-add-child-dialog/)」、起動中の画面にデバッガーをつなぐ方法は「[F5では再現しないバグを「プロセスにアタッチ」で捕まえる手順](/articles/vbnet-attach-to-process-debugging/)」で紹介しています。
