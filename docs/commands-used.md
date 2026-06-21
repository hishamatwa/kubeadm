# Commands Used

## Check cluster nodes
kubectl get nodes -o wide

## Check system pods
kubectl get pods -A -o wide

## Create nginx deployment
kubectl create deployment nginx-test --image=nginx

## Check nginx pod placement
kubectl get pods -o wide

## Expose nginx using NodePort
kubectl expose deployment nginx-test --port=80 --type=NodePort

## Check service
kubectl get svc nginx-test -o wide

## Test nginx
PORT=$(kubectl get svc nginx-test -o jsonpath='{.spec.ports[0].nodePort}')
curl http://192.168.1.3:$PORT

## Check API server port
sudo ss -lntp | grep 6443
