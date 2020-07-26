# Kubernetes Infrastructure on VPS

<img src="images/k8s.png" alt="k8s Infrastructure"/>

Any kubernetes deployment on a VPS would require both the master and running node to be available. Each server could be created through a deployment template with Helm.

Automating the calls for pod creation and deletion would likely have to be done via custom application. This application would function as an api with an endpoint to create and delete.

This solution would involve a bit of homebrew and maintance if a cluster starts having issues or secure any endpoints.

I believe this appears simplier on paper, but with the requirement of managing the nodes manually and having to build a custom app, it may take a decent amount of work 

# Later additions

Can be moved over to a managed kubernetes service like Google Kubernetes Engine or AWS' Elastic Kubernetes service. Where additional infrastructure could be configured to scale clusters.

The custom app could also be replaced with a serverless API Gateway or other similar product.