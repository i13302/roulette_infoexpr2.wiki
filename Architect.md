# ルーレット 設計

## 参考文献
* http://www.worldenjoycasino.com/?page_id=255
* https://ja.wikipedia.org/wiki/ルーレット

## Original Rule
* 掛け金がなくなるか，胴元の破産で終了
* 線の上には掛けない

## Class 設計
### Table
* アニメーション
* GUI
* コインを置く
* どこにいくら置いたかを吐き出す
* 複数掛けなし(将来的には，アリにする)

```java=.
//private int red_Num[18]=1,3,...36; // 赤色
//private int blk_Num[18]=2,4,...36; // 黒
//private int grn_Num[2]=0,00;       // 緑
private Number numbers[18+18+2];
public void setAddress(void){// テーブルにコインを置く
    clickevent(coin);
    clcikevent(address);
}
```

### Payment (dayaman)
* 支払い
* 支払い,徴収計算

### Wallet
* プレイヤー、胴元の所持金
* 破産flag

### Roulette
* 乱数発生

### Ball
* アニメーション

### Player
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

### Progress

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
昼寝

### TAKE
夕飯係兼コーディング

### だやま
広報
Payment
Number