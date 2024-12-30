# Github Actions
해당 repository를 docker로 build를 하여, docker image를 얻기 위해서 [Github action](https://docs.github.com/ko/actions)을 사용한다.  
해당 기능으로 하는 일은 다음과 같다.  
* staging/production 서버의 docker image build 및 registry에 push, gitops repository에 반영
* Compodoc build 및, GitHub pages에 배포
* ERD dbml build 및, dbdocs에 배포

# Gihub Packages
Github Action으로 build가 완료되면 나오는 docker image를 저장하기 위해서, [Github Packages](https://docs.github.com/ko/packages)에서 container registry를 사용한다.  
Github Action을 통해 push된 image는 [packages](https://github.com/orgs/gsainfoteam/packages)탭에서 확인할 수 있다.

# ArgoCD (gitops)
Build가 완료된 docker image를 실제 서버에서 돌리기 위해서 [ArgoCD](https://argo-cd.readthedocs.io/en/stable)를 이용한다.  
ArgoCD가 반영하는 Repository는 [icarus-gitops](https://github.com/gsainfoteam/icarus-gitops)이다. 따라서 해당 repository에 kubernetes yaml file이 변경된다면, 해당 변경사항이 그대로 infoteam의 aws서버에 반영이 된다. 