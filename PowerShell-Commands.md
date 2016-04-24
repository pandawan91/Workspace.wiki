### Setting Windows PowerShell path variable
```sh
$ $env:Path = "SomeRandomPath";
```

### Download files
```sh
$ $start_time = Get-Date
$ Invoke-WebRequest -Uri $uri -OutFile $outputFile
$ Write-Output "Time taken: $((Get-Date).Subtract($start_time).Seconds) second(s)"
```