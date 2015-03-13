Welcome to the LFS101x-Introduction-to-Linux-in-Chinese wiki!

#LFS101X PULL教程 

1, 打开https://github.com/tvvocold/LFS101x-Introduction-to-Linux-in-Chinese                  #先fork一份到你自己的仓库
  
2, `git clone git@github.com:你的githubID/LFS101x-Introduction-to-Linux-in-Chinese.git`        #克隆你的仓库到你的本地机
  
3, `cd LFS101x-Introduction-to-Linux-in-Chinese`
   
  `git remote add upstream https://github.com/tvvocold/LFS101x-Introduction-to-Linux-in-Chinese.git`  #添加远程主仓
 
  `git remote -v`                                                                            #确认一下   
  
  `git fetch upstream`                                                                       #与远程主仓保持同步
  `git merge upstream/master`                                                                
  
4, `git status`                                                                               
  `git add .`                                                                                 #添加文件			
  `git commit -m "完成规范编写"  `                                                             #填写修改/添加理由
  `git push origin master `                                                                   #提交本地修改到你的远程主仓
  
  
5, 发 PR 吧