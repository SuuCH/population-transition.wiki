# SWRの選定に関して

API通信を行ううえで考えうる方法として**axios**と**FetchAPI**を思いついた。しかし、これらは取得データが複雑化しがちであり、関数も再利用性に優れないと考えている。  
そこで[SWR](https://swr.vercel.app/ja/docs/getting-started)を用いることを考えた。  
[こちら](https://qiita.com/irico/items/d8f0ed7887f3c490ffa1)の記事のようにSWRのメリットを生かすことでアプリが大規模になっても手戻りなくFetcher関数を再利用できると考えている。

[#28](https://github.com/SuuCH/population-transition/issues/28) に記載

# Recoilの選定に関して
organismsコンポーネント間のデータのやりとりが必要だったので、GlobalStateを用いたデータのやりとりが必要だと考えた。
GlobalStateの管理手法として、useContext/Redux/Recoil/jotaiが挙げられる。
今回Recoilを選定した理由として、useContextやReduxとは違ってJSXの規模が小さくなりネストも少なくなる。また、HooksのuseStateの感覚で使うことができるため、使いやすさという面でもコストが低いと考えた。

[#36](https://github.com/SuuCH/population-transition/pull/36) に記載