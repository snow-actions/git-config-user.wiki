# Git config user wiki

## Similar actions

|Action|default user|specify user|config level|token|
|---|---|:-:|:-:|---|
|[snow-actions/git-config-user](https://github.com/snow-actions/git-config-user)|github-actions[bot]|:o:|local (fixed)|needless|
|[Lucky3028/git-as-gha](https://github.com/Lucky3028/git-as-gha)|github-actions[bot]|:x:|local (default)<br>global<br>system|needless|
|[dawidd6/action-git-user-config](https://github.com/dawidd6/action-git-user-config)|`${{ github.actor }}`|:o:|global (fixed)|required<br>(get email from API)|

I couldn't think of any use case that config levels other than local is useful.

Please tell me if you know.