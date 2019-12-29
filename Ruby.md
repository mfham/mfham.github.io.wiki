## [BasicObject](https://docs.ruby-lang.org/ja/latest/class/BasicObject.html)

https://ruby-doc.org/core-2.6.5/BasicObject.html

* Objectの親
* 通常のクラスはObjectまたはその他適切なクラスから派生すべき。真に必要な場合だけBasicObjectから派生させる。

### インスタンスメソッド

* !obj → true or false
* obj != other → true or false
  * obj == other を評価した後に結果を論理否定して返す
    * サブクラスで BasicObject#== を再定義しても != とは自動的に整合性がとれる🌟
      * ただし、 BasicObject#!= 自身や BasicObject#! を再定義した際には、ユーザーの責任で整合性を保つ必要あり。
* obj == other → true or false
  * このメソッドは各クラスの性質に合わせて、サブクラスで再定義するべき。
  * デフォルトでは Object#equal? と同じオブジェクトの同一性になっている🌟
* \_\_id\_\_ → integer
  * どのような整数が割り当てられるかは不定
  * Object#object_id と同じ。
    * #object_id は BasicObject にはない🌟
* \_\_send\_\_(name, *args)
* \_\_send\_\_(name, *args) {}
* equal?(other) → true or false



### privateメソッド