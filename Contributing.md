我们推荐以Fork+Pull Request的方式参与贡献。

Pull Request要求:

1. 必须基于你提交时 __最新__ 的 __master__ 分支代码
2. 必须在你自己的fork里为每个Pull Request __单独__ 创建一个新分支
3. Pull Request有变更时请直接更新单独创建的分支，不要重复提交PR。如无变更原则上不要更新创建的新分支。
4. 原则上代码应遵循 [Coding Style](https://github.com/PaperAirplane-Dev-Team/BlackLight/wiki/Coding-Style)

Commit格式:

> 模块: 标题  
>  
> 描述  
> ...  
>  
> Signed-off-by: xxx  

提交时请带上 `-s` 参数，这样就会自动添加 `Signed-off-by`

Commit信息尽量使用英文(为了和谐)

例如：

> WeiboAdapter: Introduce HackyHorizontalScrollView to avoid conflict  
> Without this patch, the HorizontalScrollView will conflict with the SwipeLayout.  
>  
> This patch denies SwipeLayout from intercepting touch event and passes it to HackyHorizontalScrollView if touched in the scroll range.  
>  
> Signed-off-by: Peter Cai \<xqsx43cxy@126.com\>