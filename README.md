# handwrite

# Androidアプリ開発 全体まとめ

Android Studio で作るアプリは、ざっくり言うと：

```text
あなたのコード
    ↓
Gradle がビルド
    ↓
APK/AAB生成
    ↓
スマホで動く
```

という流れです。

---

# 1. Android Studioとは？

Androidアプリを作るための開発ソフト（IDE）。

役割：

- コードを書く
- UIを作る
- 実行ボタン
- デバッグ
- Gradle操作

など。

---

# 2. Gradleとは？

Gradle は：

> Androidアプリを組み立てるビルドシステム

です。

C++でいう：

- Make
- CMake

みたいな存在。

---

## Gradle がやっていること

```text
Kotlin/Javaコンパイル
↓
XML処理
↓
画像まとめ
↓
ライブラリ取得
↓
APK生成
```

Android Studio の ▶ ボタンを押すと、
裏で Gradle が動いている。

---

# 3. APKとは？

APK は：

```text
Android Package
```

の略。

つまり：

> インストール可能なAndroidアプリ本体

です。

Windows の `.exe` に近い。

---

## APKの中身

APKには：

- Kotlinコード
- XML
- 画像
- ライブラリ
- 設定

全部入っている。

---

# 4. AABとは？

AAB は：

```text
Android App Bundle
```

の略。

Google Play 提出用。

---

## APKとの違い

| APK | AAB |
|---|---|
| そのままインストール可能 | Play提出用 |
| 完成品 | 部品セット |
| 開発で使う | 公開で使う |

---

## AABの流れ

```text
あなた
 ↓
.aab を Google Play に提出
 ↓
Google が端末別APKを生成
 ↓
ユーザーへ配布
```

---

# 5. ライブラリとは？

ライブラリは：

> 他人が作った便利機能

です。

例えば：

| ライブラリ | 用途 |
|---|---|
| TensorFlow Lite | AI |
| OpenCV | 画像処理 |
| Retrofit | 通信 |
| Room | DB |

---

# 6. ライブラリはどこにある？

インターネット上の：

```text
Maven Repository
```

にある。

代表：

- Google Maven
- Maven Central

---

# 7. ライブラリはどう追加する？

`app/build.gradle.kts`

に書く。

例：

```kotlin
dependencies {
    implementation("org.tensorflow:tensorflow-lite:2.14.0")
}
```

---

## 何が起きる？

```text
Gradle Sync
↓
インターネットからDL
↓
プロジェクトへ追加
↓
import可能
```

---

# 8. Androidプロジェクト構成

重要なのは主にこれ。

```text
app/
 └ src/main/
     ├ java/
     ├ res/
     └ AndroidManifest.xml
```

---

# 9. 各フォルダ説明

## `java/` または `kotlin/`

アプリ処理を書く。

例：

```text
MainActivity.kt
```

---

## `res/layout/`

画面UI(XML)。

例：

```text
activity_main.xml
```

---

## `res/drawable/`

画像。

---

## `res/values/`

文字列・色・テーマ。

---

## `AndroidManifest.xml`

アプリ全体設定。

例えば：

- アプリ名
- 権限
- 起動画面

など。

---

# 10. AndroidアプリはKotlinだけ？

違う。

使える言語：

| 言語 | 用途 |
|---|---|
| Kotlin | 標準 |
| Java | 旧標準 |
| C++ | 高速処理 |
| Dart | Flutter |
| JS | React Native |

---

# 11. C++は使える？

使える。

ただし普通は：

```text
UI → Kotlin
重い処理 → C++
```

構成。

---

# 12. あなたの手書き認識アプリだと

かなり典型的に：

```text
Kotlin
 ├ UI
 ├ Canvas
 └ TFLite呼び出し

C++
 ├ OpenCV
 ├ 文字分割
 └ 高速画像処理
```

になる。

---

# 13. Android開発の全体像

```text
Kotlin/C++コードを書く
        ↓
Android Studio
        ↓
Gradle がビルド
        ↓
APK/AAB生成
        ↓
スマホで実行
```

---

# 14. 最初に覚えるべき重要ファイル

まずはこれだけでOK。

```text
app/src/main/java/
app/src/main/res/layout/
app/src/main/AndroidManifest.xml
app/build.gradle.kts
```

---

# 15. あなたが今後よく触る場所

## UI

```text
res/layout/
```

---

## Kotlinコード

```text
java/
```

---

## AIモデル配置

```text
assets/
```

---

## OpenCV/TFLite追加

```text
app/build.gradle.kts
```

---

# 最後に超重要な理解

Android Studio が本体ではなく、

```text
Gradle が実際にアプリを作っている
```

という理解がかなり大事です。

あ