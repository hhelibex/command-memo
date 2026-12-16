# PowerShellでホスト名一覧を出力

```powershell
1..255 | ForEach-Object {
    $ip = "192.168.40.$_"
    if (Test-Connection -ComputerName "$ip" -Count 1 -Quiet) {
        $dns = Resolve-DnsName "$ip" -ErrorAction SilentlyContinue
        if ($dns) {
            $name = $dns.NameHost
            Write-Output "$ip : $name"
        } else {
            Write-Output "$ip : 不明"
        }
    }
}
```
