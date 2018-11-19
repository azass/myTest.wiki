`ツール／参照設定の「Microsoft ActiveX Data Objects 6.1 Library」にチェックする`

ption Explicit
Sub SQL_Execute()
 
    On Error GoTo ErrorProc
 
    Dim DBSrv As String
    Dim DBName As String
    Dim strSQL As String
    Dim cn As ADODB.Connection
    Dim strConn As String
 
    '----------------------------------------------------
    ' DBSrvにDBサーバ名、DBNameにデータベース名
    '----------------------------------------------------
    DBSrv = "DBSERVER\SQLEXPRESS"
    'DBSrv = "DBSERVER\SQLEXPRESS,49391" 'ポート指定有
    DBName = "db_Sales"
 
    '----------------------------------------------------
    ' 実行SQL作成(strSQLに実行したいSQL格納)
    '----------------------------------------------------
    strSQL = "INSERT INTO [Customer].[顧客住所]"
    strSQL = strSQL & "([郵便番号],[都道府県名],[市町村],[町_番地],[更新日])"
    strSQL = strSQL & "VALUES"
    strSQL = strSQL & "('9990000','東京都','港区','テスト',getdate())"
 
    '----------------------------------------------------
    ' 接続文字列の指定
    '----------------------------------------------------
    'Windows認証
    strConn = "Provider=SQLOLEDB;Data Source='" & DBSrv & "';Initial Catalog='" & DBName & "';Trusted_Connection=Yes"
    'SQL Server認証
    'strConn = "Provider=SQLOLEDB;Data Source='" & DBSrv & "';Initial Catalog='" & DBName & "';UID=【ユーザ名】;PWD=【パスワード】;"
 
    'オープン
    Set cn = New ADODB.Connection
    cn.Open strConn
 
    'SQL実行
    cn.Execute strSQL
     
    'クローズ
    cn.Close
    Set cn = Nothing
 
    Exit Sub
     
'エラー処理
ErrorProc:
 
    MsgBox Err.Number & vbCrLf & Err.Description
 
End Sub`