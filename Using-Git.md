#### Avoid entering password for every push
* Information comes from [this](https://help.github.com/articles/caching-your-github-password-in-git/) article.

Turn on the credential helper so that Git will save your password in memory for some time. By default, Git will cache your password for 15 minutes.
In Terminal, enter the following:
```{git}
git config --global credential.helper cache
```
To change the default password cache timeout, enter the following:
```{r}
git config --global credential.helper 'cache --timeout=3600'
```

#### Further reading
* See [this](https://happygitwithr.com/) for a comprehensive guide to using Git with R. 