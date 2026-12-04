# chapter01_Java基礎

## サンプルコード
class Main {
    public static void main(String[] args) {
       
        System.out.println("プログラムのはじまり");

        System.out.println("プログラムのおわり");
    }
}

public class Main {
    public static void main(String[] args) {

        System.out.println("Java" + "勉強中");

        System.out.println("梓" + "です");

        System.out.println("20" + "24");
    }
}


## 学んだこと

### 文字列

- System.out.println() を使うと文字を表示できる。
- 文字列はダブルクォーテーション("")で囲む。
- - + を使うと文字列をつなげることができた。
- "20" と "24" は数値ではなく文字列として連結された。
- ダブルクォーテーションで囲むかどうかで結果が変わる。


### コメント

- // を使うとコメントを書ける。
- コメントは実行結果には表示されない。

### 数値と計算

- 数値はダブルクォーテーション("")で囲まない。
- 数値同士は計算できる。
- ダブルクォーテーション("")で囲むと文字列として扱われる。

### プログラムの実行

- プログラムは上から順番に実行される。

## 自分で試したこと

### 文字列

public class Main {
    public static void main(String[] args) {
        System.out.println("おはよう");
        System.out.println("こんにちは");
        System.out.println("こんばんは");
    }
}

### コメント

public class Main {
    public static void main(String[] args) {

        // 朝のあいさつ
        System.out.println("おはよう");

        // 昼のあいさつ
        System.out.println("こんにちは");
    }
}

### 複数行コメント

public class Main {

    public static void main(String[] args) {

        // 朝のあいさつ
        System.out.println("おはよう");

        // 昼のあいさつ
        System.out.println("こんにちは");

        /*
        この部分は複数行コメントです。
        実行結果には表示されません。
        */

        System.out.println("こんばんは");
    }
}


### 数値と計算
public class Main {

    public static void main(String[] args) {

        System.out.println(20);

        System.out.println(10 + 5);

        System.out.println("10 + 5");

        System.out.println(20 / 4);

        System.out.println(4 * 5);

        System.out.println(10 % 3);
    }
}


## 気付いたこと

### 文字列

- 表示する文字は自由に変更できた。

### コメント

- コメントは実行結果に表示されなかった。
- コメントを書くとコードの説明を残せる。

- ### 複数行コメント

- // を使うとコメントを書ける。
- コメントは実行結果には表示されない。
- /* */ を使うと複数行コメントを書ける。

### 数値と計算

- 数値は計算される。
- 同じ 10 + 5 でも文字列にすると計算されない。
- 書き方によって表示結果が変わる。
- / を使うと割り算ができた。
- * を使うと掛け算ができた。
- % を使うと余りが表示された。
  
### プログラムの実行

- 書いた順番で表示された。
- System.out.println() を増やすと表示行も増えた。

## 分からないこと

- publicの意味
- staticの意味


