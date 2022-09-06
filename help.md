helm repo add gitlab https://charts.gitlab.io
helm repo update
helm upgrade --install infrastructure gitlab/gitlab-agent --namespace gitlab-agent --create-namespace --set image.tag=v15.4.0 --set config.token=u5iuHxGPPSF56ScsKvxYqfsHMvz49pPfAk1-2LxsPr3bjGWypw --set config.kasAddress=wss://kas.gitlab.com