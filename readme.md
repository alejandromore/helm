C:\Users\<tu-usuario>\.kube\config

# Validar tu Helm chart
helm lint ./app-basic-java

# Prueba el render de Helm
helm template app-basic-java ./app-basic-java

# Instala con Helm
helm upgrade --install app-basic-java ./app-basic-java -n app-basic --create-namespace
helm upgrade --install app-basic-java ./app-basic-java -n app-basic --set deployment.enabled=false --set service.enabled=true

# Verifica
kubectl get pods -n app-basic
kubectl get svc  -n app-basic

# Acceder a la aplicación
kubectl get svc sr-java-app -n app-basic
kubectl describe pod wl-java-app-56c8dc695b-l5sdk -n app-basic


http://110.238.64.126:8081/app-java/healthCheck
http://110.238.65.103:8081/app-java/dew-info
http://110.238.65.103:8081/app-java/clientes



kubectl get nodes
kubectl config get-contexts
kubectl cluster-info
kubectl get ns
kubectl get pods -A

# Verificar que Helm ve el cluster CCE
helm list -A
# Crear namespace
helm upgrade --install app-basic-java ./ -n app-basic --create-namespace


----------------------
# Añadir el repo oficial de ingress-nginx
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Instalar Ingress Controller en CCE
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx `
  -n ingress-nginx `
  --create-namespace `
  --set controller.service.type=LoadBalancer `
  --set controller.service.annotations."kubernetes\.io/elb\.class"=union `
  --set controller.service.annotations."kubernetes\.io/elb\.id"=0401e203-636a-431a-8937-5ab3bb55b266 `
  --set controller.resources.requests.cpu=500m `
  --set controller.resources.requests.memory=512Mi `
  --set controller.resources.limits.cpu=1000m `
  --set controller.resources.limits.memory=1Gi `
  --set controller.admissionWebhooks.enabled=false

kubectl get svc -n ingress-nginx

kubectl delete validatingwebhookconfiguration ingress-nginx-admission

kubectl delete namespace app-basic

helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl `
  -n app-basic `
  --create-namespace

helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl -n app-basic --create-namespace

helm upgrade --install app-basic-java ./app-basic-java-in-sr-wl -n app-basic --set deployment.enabled=false --set service.enabled=true --set ingress.enabled=true

kubectl -n app-basic delete svc sr-java-app
kubectl -n app-basic delete ingress wl-java-app-ingress