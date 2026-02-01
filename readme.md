# configurar login al cce
C:\Users\<tu-usuario>\.kube\config

# Verificar que Helm ve el cluster CCE
helm list -A

-------------------------------
#### Case ELB -> Service -> Deployment -> POD

# Validar tu Helm chart
helm lint ./app-basic-java-sr-wl

# Prueba el render de Helm
helm template app-basic-java ./app-basic-java-sr-wl

# Instala con Helm
helm upgrade --install app-basic-java ./app-basic-java-sr-wl -n app-basic --create-namespace
helm upgrade --install app-basic-java ./app-basic-java-sr-wl -n app-basic --set deployment.enabled=false --set service.enabled=true

---------------------
#### Case ELB -> Ingress -> Service -> Deployment -> POD

# Añadir el repo oficial de ingress-nginx (open source)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Instalar Ingress Controller en CCE
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx `
  -n ingress-nginx `
  --create-namespace `
  -f .\ingress-nginx\values.yaml

# Validar tu Helm chart
helm lint ./app-basic-java-in-sr-wl

# Prueba el render de Helm
helm template app-basic-java ./app-basic-java-in-sr-wl

# Instala con Helm
helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl -n app-basic --create-namespace

helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl -n app-basic --set deployment.enabled=false --set service.enabled=true --set ingress.enabled=true

---------------
# Verifica
kubectl get nodes
kubectl config get-contexts
kubectl cluster-info
kubectl get ns
kubectl get pods -A
kubectl get pods -n app-basic
kubectl get svc  -n app-basic

# Delete namespaces
kubectl delete namespace app-basic
kubectl delete namespace ingress-nginx

# Acceder a la aplicación
kubectl get svc sr-java-app -n app-basic
kubectl describe pod wl-java-app-56c8dc695b-l5sdk -n app-basic

# IP del Balanceador
http://182.160.28.217:80/app-java/healthCheck
http://110.238.65.103:8081/app-java/dew-info
http://110.238.65.103:8081/app-java/clientes


# Crear namespace
helm upgrade --install app-basic-java ./ -n app-basic --create-namespace

kubectl get svc -n ingress-nginx

kubectl delete validatingwebhookconfiguration ingress-nginx-admission


helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl `
  -n app-basic `
  --create-namespace

kubectl -n app-basic delete svc sr-java-app
kubectl -n app-basic delete ingress wl-java-app-ingress