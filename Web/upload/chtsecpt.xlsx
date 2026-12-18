// PowerShell branch
if(shell == "ps") {
    p.StartInfo.FileName = "powershell.exe";
    p.StartInfo.Arguments = "-Sta -Nop -NonInteractive -WindowStyle Hidden -Command " + cmd;
} else {
    p.StartInfo.FileName = "cmd.exe";
    p.StartInfo.Arguments = "/c " + cmd;
}