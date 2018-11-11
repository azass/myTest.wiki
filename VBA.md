VBA画面のツールメニュー→参照設定で以下の選択もしくは参照してください。
C:\Windows\Microsoft.NET\Framework\v4.0.30319\mscorlib.tlb（dllではありません）
Microsoft Common Language Runtime Class Library

参照してもチェックが付かない場合がありますが、その場合は参照設定が不要ですので気にせず未設定で構いません。

Sub ArrayListSort(ary() As Variant)
    Dim aryList As Object   '// ArrayList
    Dim s                   '// 文字列
    
    '// .NET FrameworkのArrayListクラスを利用する
    Set aryList = CreateObject("System.Collections.ArrayList")
 
    '// 配列をArrayListにコピー
    For Each s In ary
        Call aryList.Add(s)
    Next
    
    '// 並べ替え
    Call aryList.Sort
    
    '// 配列に再格納
    ary = aryList.ToArray
End Sub
