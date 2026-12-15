---
title: "Test Your Deployment"
LinkTitle: "Test Your Deployment"
weight: 110 
---

The DNS response is an ordered list of answers. Virtual servers that are unavailable are excluded. Available virtual servers are ordered based on the following priorities:

- **Geographic proximity**
- **Dynamic proximity**
- **Weighted round robin**

A client that receives DNS response with a list of answers tries the first and only proceeds to the next answers if the first answer is unreachable.

In this initial configuration we just want to make sure we are getting a DNS response from both devices.  Based on what we have configured so far we will gat a response based on Weighted Round Robin.  In the next chapter we will test the rest of the load balancing algorithms at our disposal. 

> [!details]- ### Client-Inside
>Step 1: Open Client-Inside
>
>{{< figure src="client-access.png" >}}
> 
>**Log in with:**
> 
>**Username:** ```fortinet```
> 
>**Password:** ```fortinet```
>
>{{< figure src="client-inside-dashboard.png" >}}
> 
>Step 2: From the terminal run "dig www.fortiware.zzz a".
> 
>You should see a response.
> 
>Step 3: Repeat for Client-Outside