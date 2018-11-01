<!DOCTYPE html>
<html lang="ja">

<head>
    <meta charset="utf-8">
    <title>test of jquery</title>
    <script src="http://code.jquery.com/jquery-1.11.0.min.js"></script>
    <script>
        var checked = {};
        $(function () {
            $("#button2").click(function (e) {
                checked = {};
                // input要素のうち、name属性が'checkItems'で、チェックされているものを取り出す
                $("input[name='checkItems']:checked").each(function () {
                    var key = $(this).val();
                    checked[key] = key;
                });
            });

            $("#clearAll").click(function (e) {
                // checked属性だけをクリアする場合
                $("input[name='checkItems']:checked").prop("checked", false);
            });

            $("#button1").click(function (e) {
                $("input[name='checkItems']:checked").prop("checked", false);
                // input要素のうち、name属性が'checkItems'で、チェックされているものを取り出す
                $("input[name='checkItems']").each(function () {
                    if (checked[$(this).val()]) {     
                        $(this).click();
                    }
                });
            });
        });
    </script>
</head>

<body>
    <input id="check1" type="checkbox" name="checkItems" value="チェックボックス1" />
    <label for="check1">チェックボックス1</label>
    ／
    <input id="check2" type="checkbox" name="checkItems" value="チェックボックス2" />
    <label for="check2">チェックボックス2</label>
    ／
    <input id="check3" type="checkbox" name="checkItems" value="チェックボックス3" />
    <label for="check3">チェックボックス3</label>
    <p><button id="button2">任意のタイミングで読み取り</button>：
        <span id="result3">(result3)</span></p>
    <p><button id="clearAll">全てクリア</button></p>
    <p><button id="button1">復活</button></p>
</body>

</html>