1.终端生成密钥
```
(base) PS C:\WINDOWS\system32> ssh-keygen -t rsa -C "442996665@qq.com"
Generating public/private rsa key pair.
Enter file in which to save the key (C:\Users\dell/.ssh/id_rsa):
Enter passphrase (empty for no passphrase)://直接回车
Enter same passphrase again://直接回车
Your identification has been saved in C:\Users\dell/.ssh/id_rsa
Your public key has been saved in C:\Users\dell/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:EhhXCB/cJc1MF50769wDmEf5ZEgC/m3TAadAWFs8VA0 442996665@qq.com
The key's randomart image is:
+---[RSA 3072]----+
|    ooo+oBB+=*E=.|
|     =o.oo+o++* .|
|    . o  . .o.+o |
|       .  . .++o.|
|      . S  .++++ |
|       .   o.oo. |
|            .o.. |
|              o..|
|                .|
+----[SHA256]-----+
```

powershell
```
(base) PS C:\WINDOWS\system32> type $env:USERPROFILE\.ssh\id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDZ9PDpgtTowIQpC9LXncpPAjSQFMXHo6/JRdpRlaQBkNBd/Zdlcx/l6Vr2z3ysMq2HxSCWL6jb+RSVz1wpJ/P1ivrSfugjYjbqPEuACKgkzU2qbqlLkh5MbhbTp7URTSXJYfhVgoLWIBLzgcBf4KWLKa2ya3MSDMNHNX6ZI1PvkeVPjWbTPuCecsdfZbAHftV4A0fZlYKPjr4wC320g8nS4DBcGP4uYQ86C9AsCxsl/6NDFUoTOfUKS4y+rKx6Ns7F/2wU3GqMPqOiqtKftB29JTwNblHhvdcWu7YKjWTzfn8w4oE+0TJdOo9PsJmu42twCNiPuiQ/7gmyxtk3ixz2kGR/HeHKSVagIvK+fn3ISj5KYoILKwht0xik+8yg3AHPWODIeQ9p7aP2Ym78eXAcecHSVSC0vqMEbA3yVb99j0YkUarpgxMJOSIfWE1enNkCv4xy5UHC4DBvn8P7OGCI6WuewVE7vaS4pSLoo3AR5+nnTJvFsnLZfsgRBQCc8E8= 442996665@qq.com
```
2.github官网添加密钥
![[Pasted image 20260401130441.png]]
![[Pasted image 20260401130455.png]]

3.测试
```
(base) PS C:\WINDOWS\system32> icacls $env:USERPROFILE\.ssh\config /inheritance:r
已处理的文件: C:\Users\dell\.ssh\config
已成功处理 1 个文件; 处理 0 个文件时失败
(base) PS C:\WINDOWS\system32> icacls $env:USERPROFILE\.ssh\config /grant:r "$($env:USERNAME):(R,W)"
已处理的文件: C:\Users\dell\.ssh\config
已成功处理 1 个文件; 处理 0 个文件时失败
(base) PS C:\WINDOWS\system32> ssh -T git@github.com
The authenticity of host 'github.com (20.205.243.166)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? y
Please type 'yes', 'no' or the fingerprint: yes
Warning: Permanently added 'github.com' (ED25519) to the list of known hosts.
Hi hxane0! You've successfully authenticated, but GitHub does not provide shell access.
```

4.创建仓库

5.创建本地git项目
![[Pasted image 20260401131402.png]]

![[Pasted image 20260401131531.png]]
在这里创建git文件！

![[Pasted image 20260401133211.png]]

6.远程提交
rm -rf .git
git init
git branch -M main
git remote add origin git@github.com:hxane0/AGV_car_MR_project.git
git add .
git commit -m "clean init"
git push -u origin main
![[Pasted image 20260401134123.png]]
之后修改：
git status
git add .
git commit -m "你的提交说明"
git push