# ルーレット 設計

## 参考文献
* http://www.worldenjoycasino.com/?page_id=255
* https://ja.wikipedia.org/wiki/ルーレット
* http://www.takana.info/java/ (Java Applet)
    * <a href="./Roulette.zip">Roulette.zip</a>

## Original Rule
* 掛け金がなくなるか，胴元の破産で終了
* 線の上には掛けない
* 0,00,1~36に賭けることができる．ただし，内部データ上は，0~37を用意し，37を00とする．

## Class 設計
### Table (竹原)
* アニメーション
* GUI
* 複数掛けなし(将来的には，アリにする)
* 賭ける場所の取得値は以下の通り  

|数字|値|
|----|----|
|0|0|
|...|...|
|36|36|
|37|00|
|38|SMALL|
|39|MIDDLE|
|40|LARGE|
|41|LOW|
|42|HIGH|
|43|PARILLINEN(偶数)|
|44|PARITON(奇数)|
|45|RED|
|46|BLACK|

### Payment (dayaman)
* 支払い
* 支払い,徴収計算

### Wallet (飯國)
* プレイヤー、胴元の所持金
* 破産flag

### Roulette (竹原)
* 乱数発生

### Ball (竹原)
* アニメーション

### Player (飯國)
* メンバにWalletを持つ
* 掛ける場所と金額の設定
* 払い戻しを受け取る

#### Member

```java= 
private int coin;    // 賭ける金
private int address; // 賭ける場所

public Player(int cash) { this.wallet = new Wallet(cache); }
public void setWallet(Wallet);
public Wallet getWallet(void);
public void setTable(Table table,int address){
    table.setAddress(address);
}
public int getAddress(Table table) {
    return table.getAddress(); 
}
public int payCoin(){
    scan(stdin,coin) //なんか入力受け付ける
    if(0<=coin<=this.getWallet())
    return coin;
}
```

### Number(dayaman)

#### Member
```java=
private static enum Color { BLACK, RED, GREEN };
private int number;
public Color getColor();
public string toString();
```

### Progress (飯國)

* ゲーム全体の進行を行う。
* Mainメソッドはここ
* Windowの描画も行う

#### Method
```java=
public void main(int argc,String str){
    Player player = new Player(playerCache);
    Player dealer = new Player(dealerCache);
       
    player.getWallet();
    
    Table table = new Table();
    player.setTable();  
}
```

---

## 処理フロー
1. プレイヤーが賭ける場所と金額を設定
2. お金が胴元の財布へ移動
3. 抽選
4. 払い戻し処理
5. 破産判定 if(破産) goto 7.
6. goto 1.
7. 終了


## 役割分担
### GUNI
Progress
Payment
Player
コードレビュー

### TAKE
Table, Infomation, Ball, Roulette, NumbersTableのfix

### だやま
広報
Payment
Number
