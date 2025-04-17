## Management Groups

Management group is a container under a tenant. It contains a collection of Subscriptions. It’s a top-level hierarchy which is responsible for holding polices.

![image](https://github.com/user-attachments/assets/1bcb304e-82b1-4b33-ad1a-db4e72df032b)

## Subscriptions

Subscription is a container for resources & Services by which Microsoft allows us to access resources and services. 
Note: We can move subscriptions across management groups but not tenants

![image](https://github.com/user-attachments/assets/fb879dd5-dc15-4382-a280-1d76a6c22216)

![image](https://github.com/user-attachments/assets/9f8dbbae-b5c7-45f7-a7d9-8a7d73909e81)

## When to use Subscription

1. For Environment Seperation: We use subscriptions to seperate the roles and policies across environments such as development, test, production for better governance

2. Cost management: Manage cost efficiently.

3. Access Control: Apply role-based access control (RBAC) at the subscription level to manage permissions for different teams or users.

4. Disaster Recovery: Use separate subscriptions for disaster recovery setups to ensure isolation and reliability

## Resource Groups

A resource group is a group which has a unique name, a location and it is a global service. It shares same life cycle. It is a logical container which logically organises resources and manage them.

![image](https://github.com/user-attachments/assets/4a8d1887-c3a8-48eb-acbc-cbaf7fae2cae)

## Resource Tagging

We use resource tagging to identify one resource from other. Its is a best practice to use resource tagging as it helps to organise and maintain resources as it contains metadata. It cannot be inherited.

Why we use: 
1. Resource Management 
2. Cost management
3. Operation management
4. Security 
5. Governance

![image](https://github.com/user-attachments/assets/db877833-39c8-457c-b20b-872c5ed73d98)

![image](https://github.com/user-attachments/assets/8ab33111-e614-451b-a234-b2ccbb227863)

## Cost-Billing management

https://docs.microsoft.com/en-us/azure/cost-management-billing/