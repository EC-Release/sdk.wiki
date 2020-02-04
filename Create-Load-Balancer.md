This page describe the steps to create new load balancer and register the targets

- Prerequisite – Provision the EC2 instances ready which needs to load balance

- Login into AWS and navigate to EC2

- Click on ‘Load Balancers’ on left panel under ‘LOAD BALANCING’

[[/images/Create_LoadBalancer/1_EC2_page.png|EC2 page]]

- Select Application Load Balancer from the options

[[/images/Create_LoadBalancer/2_Create_load_balancer.png|Create Load Balancer]]

- Configure Load Balancer
  - Give appropriate name for load balancer
  - Select scheme
    - ‘internet-facing’ for external load balancer and connects to onprem network via public internet with proxy
    - ‘internal’ for internal load balancer and connects to onprem with no proxy
  - Make sure to have HTTPS listener added
  - Select ‘Availability Zones’ and ‘Subnets’ for which we want to load balance
  - ’Tags’ are important for audit purposes. Make sure to add business defined tags and defined values

[[/images/Create_LoadBalancer/3_Configure_Load_Balancer_1.png|Configure Load Balancer]]

[[/images/Create_LoadBalancer/4_Configure_Load_Balancer_2.png|Configure Load Balancer]]

- Upload the certificates for HTTPS listener

[[/images/Create_LoadBalancer/5_Configure_Security_Settings.png|Upload SSL certificates]]

- Create or select Security Groups. Please recheck and get confirmation with admins for inbound and outbound traffic rules defined in security group.

[[/images/Create_LoadBalancer/6_Configure_Security_Groups.png|Configure Security Groups]]

- Select, If Target Group already defined. Otherwise – 
  - Define appropriate name for Target Group
  - Select ‘Instance’ as Target Type
  - Select HTTPS protocol and update the port number where request supposed to listen
  - Update ‘Health checks’ and advance settings if needed

[[/images/Create_LoadBalancer/7_Configure_Routing.png|Configure Routing]]

- Register the Targets

[[/images/Create_LoadBalancer/8_Register_Targets.png|Register Targets]]

- Finally review and click on create button to create new load balancer

### Create rule to redirect traffic

- Login into AWS and navigate to EC2
  - Click on Load Balancers on left navigation
  - Select the load balcner
  - Select 'Listeners' tab and click on 'View/edit rules'

[[/images/Create_LoadBalancer/9_Redirect_traffic.png|Create rules]]

- Defined rules for /health and /agent as follows

[[/images/Create_LoadBalancer/10_Redirect_traffic_Create-rule.png|Create rules]]