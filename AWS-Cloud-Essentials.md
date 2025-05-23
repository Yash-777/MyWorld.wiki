#### [AWS Free Tier](https://aws.amazon.com/free/)
 * [Root user](https://signin.aws.amazon.com/signin?redirect_uri=https%3A%2F%2Fus-east-1.console.aws.amazon.com%2Fec2%2Fhome%3FhashArgs%3D%2523Settings%253Av%253D3%253B%2524case%253Dtags%253Afalse%25255C%252Cclient%253Afalse%253B%2524regex%253Dtags%253Afalse%25255C%252Cclient%253Afalse%253Btab%253Dzones%26isauthcode%3Dtrue%26oauthStart%3D1747212039317%26region%3Dus-east-1%26state%3DhashArgsFromTB_us-east-1_f5efabb915043069&client_id=arn%3Aaws%3Asignin%3A%3A%3Aconsole%2Fec2-tb&forceMobileApp=0&code_challenge=-N8vmVZmdz6NQFh1cn2rCRsLAOzBV9yz5ng29ukP6GM&code_challenge_method=SHA-256) Account owner that performs tasks requiring unrestricted access.

----
🌐 AWS Concepts

AWS Cloud Essentials - [GETTING STARTED GUIDE](https://aws.amazon.com/getting-started/cloud-essentials/)

 * [AWS Management Console](https://console.aws.amazon.com/?nc2=h_m_mc)
 * [AWS Billing and Cost Management](https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#) [Account](https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/account?nc2=h_m_ma) 

---

Amazon Elastic Compute Cloud (EC2) : Create, manage, and monitor virtual servers in the cloud.


----
----

> 🗺️ AWS Network Architecture Overview

Amazon Web Services (AWS) provides a highly reliable, scalable, and secure global infrastructure. Understanding the hierarchy and relationship between Regions, Availability Zones, VPCs, Subnets, and Networking Components is fundamental to architecting solutions in AWS.

> [🌍 Regions and Zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)

Amazon EC2 is hosted in multiple locations world-wide. These locations are composed of AWS Regions, Availability Zones, Local Zones, AWS Outposts, and Wavelength Zones.

 * **Regions** are separate geographic areas.
 * **Availability Zones** are multiple, isolated locations within each Region.
 * **Local Zones** provide you with the ability to place resources, such as compute and storage, in multiple locations closer to your end users.
 * **Wavelength Zones** provide you with the ability to build applications that deliver ultra-low latencies to 5G devices and end users. Wavelength deploys standard AWS compute and storage services to the edge of telecommunication carriers' 5G networks.
 * **AWS Outposts** brings native AWS services, infrastructure, and operating models to virtually any data center, colocation space, or on-premises facility.

AWS operates state-of-the-art, highly available data centers. Although rare, failures can occur that affect the availability of instances that are in the same location. If you host all of your instances in a single location that is affected by a failure, none of your instances would be available.

#### 🏢 [AWS **Region**](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) = Branch Head Office

A Region is a large geographic area in the world (like Mumbai, Virginia, or Ireland) where AWS provides its services. Each region contains multiple data centers, which are grouped into Availability Zones.

Regions are independent — they don't share infrastructure or resources with other regions. When you create AWS resources (like EC2 instances or databases), you choose a specific region to host them.

When you are preparing to deploy a workload, consider which Region or Regions best meet your needs. For example, select a Region that has the **AWS services and features** that you need. Also, you can **lower network latency** when you **select a Region that is close to the majority of your users**.

Account types

 * An **AWS account** provides multiple Regions so that you can create AWS resources in the locations that meet your requirements. For example, you want to create resources in Europe to be closer to your European customers or to meet legal requirements.
 * An **Amazon AWS (China) account** provides access to the Beijing and Ningxia Regions only. [Amazon Web Services China Regions](https://www.amazonaws.cn/en/about-aws/china/?trk=d8b0fa1f-e1d3-4575-8d86-b98232453066)
 * 📝 An **AWS GovCloud (US) account** provides access to the AWS GovCloud (US-West) Region and the AWS GovCloud (US-East) Region. AWS GovCloud (US-East and US-West), operated by U.S. citizens on U.S. soil that enable secure, scalable, and <a href="https://pages.awscloud.com/govcloud-resiliency-imperatives-for-cios-with-sensitive-and-highly-available-cloud-environments.html">resilient enterprise cloud architectures</a>

<details>
<summary>AWS GovCloud (US-East and US-West), operated by U.S. citizens on U.S</summary>
What it is: AWS GovCloud is a specialized region that is isolated from other AWS commercial regions and designed to comply with strict U.S. government requirements (such as ITAR, FedRAMP, and CJIS).
It provides cloud services for government agencies and contractors, allowing them to store sensitive data in a compliant and secure environment.

Location: AWS GovCloud has two main regions:
 * GovCloud (US-East) – Located in the U.S. East region.
 * GovCloud (US-West) – Located in the U.S. West region.

Why it's different:

 * **Compliance**: It supports a variety of U.S. government compliance programs.
 * **Isolation**: The infrastructure is separate from AWS's commercial regions to meet security and compliance needs.
 * **Restricted Access**: Only U.S. persons (i.e., citizens or permanent residents) are allowed to manage resources in AWS GovCloud.

Example: Think of AWS GovCloud as a special building inside AWS with higher security, where only authorized government contractors or federal agencies can access sensitive data.

</details>

You can't describe or access the Regions of one type of account from another. For example, you can't access the AWS GovCloud (US) Regions or the China Regions from an AWS account.

<details><summary><a href="https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html?icmpid=docs_console_unmapped">Specify which AWS Regions your account can use</a></summary>

| Regions enabled by default | Regions disabled by default |
| :-- | :-- |
| <ul class="itemizedlist"><li class="listitem"><p>US East (N. Virginia)</p></li><li class="listitem"><p>US East (Ohio)</p></li><li class="listitem"><p>US West (N. California)</p></li><li class="listitem"><p>US West (Oregon)</p></li><li class="listitem"><p>**Asia Pacific (Mumbai)**</p></li><li class="listitem"><p>Asia Pacific (Osaka)</p></li><li class="listitem"><p>Asia Pacific (Seoul)</p></li><li class="listitem"><p>Asia Pacific (Singapore)</p></li><li class="listitem"><p>Asia Pacific (Sydney)</p></li><li class="listitem"><p>Asia Pacific (Tokyo)</p></li><li class="listitem"><p>Canada (Central)</p></li><li class="listitem"><p>Europe (Frankfurt)</p></li><li class="listitem"><p>Europe (Ireland)</p></li><li class="listitem"><p>Europe (London)</p></li><li class="listitem"><p>Europe (Paris)</p></li><li class="listitem"><p>Europe (Stockholm)</p></li><li class="listitem"><p>South America (São Paulo)</p></li></ul> | <ul class="itemizedlist"><li class="listitem"><p>Africa (Cape Town)</p></li><li class="listitem"><p>Asia Pacific (Hong Kong)</p></li><li class="listitem"><p>**Asia Pacific (Hyderabad)**</p></li><li class="listitem"><p>Asia Pacific (Jakarta)</p></li><li class="listitem"><p>Asia Pacific (Malaysia)</p></li><li class="listitem"><p>Asia Pacific (Melbourne)</p></li><li class="listitem"><p>Asia Pacific (Thailand)</p></li><li class="listitem"><p>Canada West (Calgary)</p></li><li class="listitem"><p>Europe (Milan)</p></li><li class="listitem"><p>Europe (Spain)</p></li><li class="listitem"><p>Europe (Zurich)</p></li><li class="listitem"><p>Israel (Tel Aviv)</p></li><li class="listitem"><p>Mexico (Central)</p></li><li class="listitem"><p>Middle East (Bahrain)</p></li><li class="listitem"><p>Middle East (UAE)</p></li></ul> |

</details >

<details><summary>The following table lists are some of the Regions provided by an AWS account.</summary>

<table id="w136aab7c13b7">
<thead>
  <tr>
    <th>Region Code</th>
    <th>Region Name</th>
    <th>AZs (AZ ID's)</th>
    <th>Geography</th>
    <th>Opt-in status</th>
  </tr>
</thead> 
  <tbody><tr>
    <td tabindex="-1">us-east-1</td>
    <td tabindex="-1">US East (N. Virginia)</td>
    <td tabindex="-1">6</td>
    <td tabindex="-1">United States of America</td>
    <td tabindex="-1">Not required</td>
  </tr>
  <tr>
    <td tabindex="-1">us-east-2</td>
    <td tabindex="-1">US East (Ohio)</td>
    <td tabindex="-1">3</td>
    <td tabindex="-1">United States of America</td>
    <td tabindex="-1">Not required</td>
  </tr>
  <tr>
    <td tabindex="-1">us-west-1</td>
    <td tabindex="-1">US West (N. California)</td>
    <td tabindex="-1">3&nbsp;&nbsp;†</td>
    <td tabindex="-1">United States of America</td>
    <td tabindex="-1">Not required</td>
  </tr>
  <tr>
    <td tabindex="-1">us-west-2</td>
    <td tabindex="-1">US West (Oregon)</td>
    <td tabindex="-1">4</td>
    <td tabindex="-1">United States of America</td>
    <td tabindex="-1">Not required</td>
  </tr>

  <tr>
    <td tabindex="-1">ap-south-2</td>
    <td tabindex="-1">Asia Pacific (Hyderabad)</td>
    <td tabindex="-1">3 (aps2-az1, aps2-az2, aps2-az3)</td>
    <td tabindex="-1">India</td>
    <td tabindex="-1">Required</td>
  </tr>
  <tr>
    <td tabindex="-1">ap-south-1</td>
    <td tabindex="-1">Asia Pacific (Mumbai)</td>
    <td tabindex="-1">3 (aps1-az1, aps1-az2, aps1-az3)</td>
    <td tabindex="-1">India</td>
    <td tabindex="-1">Not required</td>
  </tr>
  
</tbody></table>

</details>

----

> Region vs [Zones](https://us-east-1.console.aws.amazon.com/ec2/home?region=us-east-1#Settings:v=3;$case=tags:false%5C,client:false;$regex=tags:false%5C,client:false;tab=zones) : Switch Regions to manage Zones for a different AWS Region.

| [Regions and Nodes](https://us-east-1.console.aws.amazon.com/billing/home?region=us-east-1#/account?AWS-Regions) Ex: Asia Pacific (Mumbai) - **`ap-south-1`** |
| :--: |
| <table><thead><tr><td colspan=3 align="center"><ul><li>[https://`eu-north-1`.console.aws.amazon.com/console/home?region=`eu-north-1`](https://eu-north-1.console.aws.amazon.com/console/home?region=eu-north-1)</li><li>[https://`us-east-1`.console.aws.amazon.com/console/home?region=`us-east-1`](https://us-east-1.console.aws.amazon.com/console/home?region=us-east-1#)</li><li>[https://`ap-south-1`.console.aws.amazon.com/ec2/home?region=`ap-south-1`](https://ap-south-1.console.aws.amazon.com/ec2/home?region=ap-south-1)</li></ul></td></tr></thead> <tbody><tr><td>![image](https://github.com/user-attachments/assets/285c0e04-95e5-442f-a7f9-93834d6e8f11)</td><td><img src="https://private-user-images.githubusercontent.com/17373064/444228095-705792ac-7df0-42a1-b5f0-405caf166c27.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NDczMzA4NzIsIm5iZiI6MTc0NzMzMDU3MiwicGF0aCI6Ii8xNzM3MzA2NC80NDQyMjgwOTUtNzA1NzkyYWMtN2RmMC00MmExLWI1ZjAtNDA1Y2FmMTY2YzI3LnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA1MTUlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwNTE1VDE3MzYxMlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWM0MDc2MjU3ZmMyMGVmN2U4NDFhMzRlN2IwN2MxOWM1ZDk5Y2VjYTE0Njk5NjZlYWNjZDRlNDc0NjQ0N2I3YzcmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.4tOocsHIA1QJp9sVbgMp__T6ZpQIbr-lRaac4rTtiak" alt="image" height="300px" content-type-secured-asset="image/png"></td><td>[workshop.aws](https://disaster-recovery.workshop.aws/en/intro/infra-aws/regions-az.html)<br/>![image](https://github.com/user-attachments/assets/ff2f4995-a4d7-4c72-9a70-20c306c92cf1)</td></tr></tbody> </table>     |
| ![image](https://github.com/user-attachments/assets/5591c19d-60e3-4e2b-90bf-363405fcd489) |

| Availability Zones | Local Zones | Wavelength Zones | AWS Outposts |
| :--: | :--: | :--: | :--: |
| `us-west-2a` | `us-west-2-lax-1` in Los Angeles | us-west-1-wl1-den-wlz-1 | customer premises `us-west-2` |
| ![](https://github.com/user-attachments/assets/dc5bb11f-6abe-495e-bfb3-9220e9cf1e7b) | ![image](https://github.com/user-attachments/assets/3f790d63-33b7-4615-b9c3-343fc3ce5cd9) | ![image](https://github.com/user-attachments/assets/24f69779-c205-45bd-9aa1-6ddad90507cb)  | ![image](https://github.com/user-attachments/assets/103ac801-890f-4aec-b811-70f1787b90be) |

#### 🏢 `AWS Availability Zone (AZ)` = Area-Wise Offices

An Availability Zone (AZ) is one or more data centers within a region. These data centers have their own power, cooling, and networking to keep them running independently.

AZs are close enough to each other to allow fast communication, but they are built separately so that if one has an issue (like a power failure), the others are not affected.

Example AZ names: `ap-south-1a`, `ap-south-1b`, etc.

AZs in the same region are connected by low-latency, high-speed links, allowing them to work together efficiently. This setup increases availability and fault tolerance.

<table><thead><tr><td colspan=2 align="center"><a href="https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html">AWS Availability Zones</a></td></tr></thead><tbody><tr><td><p>Each Region has multiple, isolated locations known as Availability Zones.<br/>The code for an Availability Zone is its Region code followed by a letter identifier.<br/>For example, `us-east-1a`.<br/><br/>By launching EC2 instances in multiple Availability Zones, you can protect your applications <br/>from the failure of a single location in the Region.<br/>The following diagram illustrates multiple Availability Zones in an AWS Region.<br/>Availability Zone A and Availability Zone B each have one subnet, and each subnet has EC2 instances.<br/> Availability Zone C has no subnets, therefore you can't launch instances into this Availability Zone.</p></tb><td> <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html#concepts-availability-zones">The following diagram illustrates multiple Availability Zones in an AWS Region.</a> <br/> <img src="https://github.com/user-attachments/assets/dc5bb11f-6abe-495e-bfb3-9220e9cf1e7b"> </td></tr></tbody></table>



> 🧠 **Key relationships**

 * A Region contains multiple Availability Zones.
 * An Availability Zone is part of only one region.
 * You can deploy your applications across multiple AZs in the same region for high availability and disaster recovery.

> 🧩 Example: Imagine AWS is like a chain of supermarkets:

 * A Region is like a city where AWS has stores.
 * An Availability Zone is like a separate store in different neighborhoods of that city.
 * If one store has a power outage, other stores in the city (AZs) still work.
 * And if there's a problem in one city (Region), it doesn't affect stores in another city.

#### 🌐 AWS Local Zones = Small Branch Offices

Local Zones are like small branch offices in a city (usually near a major region). These are connected to a larger AWS region but provide low-latency services for users or workloads closer to those locations.

Example: 
 * AWS Region = "Main Head Office in New York"
 * Local Zone = "Branch office in Los Angeles" for specific workloads needing low-latency, like gaming applications.

#### 🏠 AWS Outposts = Mini Branches in Your Own Data Center

Outposts are like miniature branch offices that are built directly inside your own physical data center. These are AWS-managed racks that extend AWS infrastructure into your on-premises environment.

Example:
 * Main Head Office = "AWS Data Center in New York"
 * Outposts = "Small AWS office within your own data center in California"

AWS takes care of the management, but you're still running some workloads on-premises for specific needs.

#### 🌍 AWS Wavelength Zones = Edge Locations for Mobile & 5G

Wavelength Zones are special places where AWS has set up edge data centers. These are used primarily for low-latency applications like 5G, gaming, or AR/VR, and they bring AWS resources closer to users' devices.

Example:
 * Wavelength Zone = "A small server in a telecom provider's building near your customers" (for real-time apps like gaming or VR)



📊 Comparison Table:

Concept | Real-World Analogy | Purpose
-- | -- | --
Region (Head Office) | Main Office Building in a City | Physical location where AWS resources are run.
Availability Zone (AZ) | Area-Wise Office in the City | Isolated data centers in the same region for redundancy.
Local Zone | Small Branch Offices in a City | Extends AWS to smaller locations for low-latency services.
Outposts | Mini Branch in Your Own Data Center | AWS infrastructure managed in your on-premises environment.
Wavelength Zones | Edge Data Centers in Telecom Providers' Buildings | Low-latency services for 5G, gaming, AR/VR, etc.

> 🧠 Simple Explanation of Key Terms:

 * Region (Head Office): AWS global presence divided into multiple regions (e.g., US-East-1, EU-West-1). These are large geographic areas that host your resources.

 * Availability Zone (Area-Wise Office): Multiple AZs exist in each region. Think of each AZ as a separate office that helps ensure your workloads stay online even if one office (AZ) faces an issue.
   * 🚀 Best Practices: Use AZs for Fault Tolerance: Spread your workloads across multiple AZs within a region for high availability.
 * Local Zones (Small Branch Offices): Smaller, nearby locations within a region that provide low-latency access for things like gaming or media.
   * 🚀 Best Practices: Leverage Local Zones for Low-Latency: Use Local Zones when you need to serve users with extremely low latency (e.g., gaming, live streaming).
 * Outposts (Mini Branches): AWS infrastructure that you can set up inside your own building or data center to extend AWS services locally.
   * 🚀 Best Practices: Outposts for Hybrid Cloud: If you need to run some services on-premises but want AWS-like management, consider Outposts.
 * Wavelength Zones (Edge Locations): Super-close-to-user infrastructure deployed by AWS at the edge of mobile networks (like 5G towers) to handle latency-sensitive apps.
   * 🚀 Best Practices: Wavelength for 5G: If you’re developing mobile apps or 5G applications, Wavelength Zones are key to reducing latency.


----
----





----

> [Sign up for AWS](https://signin.aws.amazon.com/signup?request_type=register)

Billing Information - Secure verification : We will not charge you for usage below AWS Free Tier limits. We may temporarily hold up to $1 USD (or an equivalent amount in local currency) as a pending transaction for 3-5 days to verify your identity.

 * [Registration KYC](https://portal.aws.amazon.com/billing/signup?redirect=success&x-awsbc-xsrf-token=WjVDQVpBQVdpU2pnOGhpd3Y0alhPVWRXdFBRRGNBaFN5OGdmMEtrWlJ4a3wtNTc5OTcyODQ3MTY5OTU4ODI2MXwxfDIwMjUtMDUtMTNUMDk6MjY6MDUuMTI5Wg%3D%3D&paymentProcessingSourceId=64cb647e-10cc-66a9-9fd7-eee0668758ac&status=SUCCESS#/kyc)
 * [Registration-confirmation - Getting Started using AWS Free Tier](https://aws.amazon.com/registration-confirmation/)

New: Resource search
Type "/Resources" (forward slash) to focus search results on resources such as EC2 instances, S3 buckets, and more.

----
----




>> 🛡️ AWS VPC & Subnet Limits (Per Region)


#### 🛡️ [Virtual private cloud (VPC)](https://console.aws.amazon.com/vpc/) <sup>[aws-vpc-infrastructure](https://medium.com/aws-infrastructure/create-aws-vpc-infrastructure-with-terraform-308afed9fe31)</sup>

| [What is Amazon VPC?](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) | For more information, see [Amazon Virtual Private Cloud (Amazon VPC)](https://aws.amazon.com/vpc/) |
| :-- | :-- |
| <table><tbody><tr><td>With Amazon Virtual Private Cloud (Amazon VPC), you can launch AWS<br/>resources in a logically isolated **virtual network** that you've defined.<br/>This virtual network closely resembles a traditional network that you'd<br/>operate in your own data center, with the benefits of<br/>using the scalable infrastructure of AWS.<br/><p>The following diagram shows an example VPC. The VPC has one subnet in each of the<br/> Availability Zones in the Region, EC2 instances in each subnet,<br/> and an internet gateway to allow communication between the resources in<br/>your VPC and the internet.</p><ul><li>A VPC (Virtual Private Cloud) is a virtual network dedicated to your AWS account.<li>You define the IP range (CIDR block) and manage routing, subnets, and gateways.<li>Think of it as your own private data center in the cloud.</ul></td></tr></tbody></table> | ![image](https://github.com/user-attachments/assets/91e37cb6-aa72-44c4-9563-5664e75cccbc)  |

Does VPC belong to a region or zone?

 * ✅ A VPC is regional. VPC is like a **private network inside AWS**.
 * 👉 A VPC (Virtual Private Cloud) covers all the Availability Zones (AZs) in a region.
 * When you create a VPC, it's available across multiple AZs within the same region only.



> 📦 Subnets

What is a subnet?

 * A subnet is a segment of the VPC’s IP address range.
 * Subnets divide the VPC’s IP space into smaller chunks.

Subnet scope:

 * ✅ A subnet is tied to a single Availability Zone.
 * You must specify an AZ when creating a subnet.
 * Types of subnets:
   * Public subnet:
     * Has a route to the Internet Gateway.
     * Instances in this subnet can have public IPs and access the internet.
   * Private subnet:
     * No direct route to the Internet Gateway.
     * Used for internal services like databases.

🧠 Key relationship:

 * A VPC spans a region, but subnets live in a single AZ.
 * You typically create one subnet per AZ for high availability.

----


----


