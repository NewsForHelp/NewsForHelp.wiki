# お手伝い速報　現地調整内容

### *STB側アプリインストール時設定
app-stb/js/util.js<br>
var ipArray = ['10.11.12.152','10.11.12.153']; //スマホIP初期値 <br>
var POST_PORT_NO='8080'; //ポート初期値<br>
<br>

### スマホ側アプリインストール時設定
app-smp/js/app.js<br>

２行目 ポートを変更するには数値を変更してください。<br>
var port = 8080;<br>
<br>
9行目〜11行目 洗濯機(上)とコンロ(下)のコメントを切り替えてください。<br>
<br>
// 洗濯機とコンロの切り替え<br>
var applianceSetting = washerSetting;<br>
//var applianceSetting = stoveSetting;<br>

