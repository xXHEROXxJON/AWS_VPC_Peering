<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Peering

**Project Link:** [View Project](https://nextwork.ai/projects/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16)

**Author:** Jonathon Davila

---

![](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_88727bef)

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will demonstrate VPC peering.  I'm doing this project to learn how to create multiple VPC's and have them conenct to one another.

### What is Amazon VPC?

Amazon VPC is private section withing AWS for me to create resources and EC2 instances while controlling how they connect and communicate with each other over the internet.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create multiple VPCs, setup, and test connections between the instances between them both.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how easily things can be missed if you dont check all of your configurations. For instacne not updating the security groups to allow connections caused a ping command to not reach the second EC2 instance.

### This project took me...

This project took me about an hour with the follow along video. I did get ahead as I am starting to remember more of what I am doing.

## In the first part of my project...

### Step 1 - Set up my VPC

In this step, I will be setting up 2 VPCs instead of one. This will allow me to build them and test the connections.

### Step 2 - Create a Peering Connection

In this step, I will be setting up a VPC peer to allow connection between the two of them.

### Step 3 - Update Route Tables

In this step, I will setup a route table to allow the communication connections between the VPCs.

### Step 4 - Launch EC2 Instances

In this step, I will create an EC2 instance in each VPC this will allow me to test the peering connection I have created.

## Multi-VPC Architecture

I started my project by launching two VPCs

The CIDR blocks for VPCs 1 and 2 are created unique from one antoher. They have to be unique because it prevents overlapping from one another, which could cause routing and connection issues.

### I also launched 2 EC2 instances

I didn't set up key pairs for these EC2 instances because using AWS EC2 connection manages this for me already and another one is not needed.

![Multi-VPC Architecture](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_11111111)

## VPC Peering

A VPC peering connection is a way for your VPCs to connect to each other without having to use the public internet.

VPCs would use peering connections to communicate wiht one another

The difference between a Requester and an Accepter in a peering connection is one is the sender and the other is the receiver of the connection.

![VPC Peering](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_1cbb1b88)

## Updating route tables

After accepting a peering connection, my VPCs' route tables need to be updated because they need to have a way to conenct privately.

My VPCs' new routes have a destination to each other. The routes' target was setup to just connect to the internet gateway.

![Updating route tables](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_4a9e8014)

## In the second part of my project...

### Step 5 - Use EC2 Instance Connect

In this step, I will be using EC2 connection to test the connections between the two instances.

### Step 6 - Connect to EC2 Instance 1

In this step, I will test the connection again after assigning an elastic IP.

### Step 7 - Test VPC Peering

In this step, I will test the connection from instance 1 to instance 2

## Troubleshooting Instance Connect

Next, I used EC2 Instance Connect to try and make a connection to my other VPC instance.

I was stopped from using EC2 Instance Connect becuase the Public IPV4 on the EC2 instance was disabled.

![Troubleshooting Instance Connect](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7685490c)

## Elastic IP addresses

To resolve this error, I set up Elastic IP addresses. Elastic IP addresses are a static IP addresses allocated to my VPCs by AWS.

Associating an Elastic IP address resolved the error because it provided an public IPV4 address.

![Elastic IP addresses](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_45663498)

## Troubleshooting ping issues

To test VPC peering, I ran the command ping

A successful ping test would validate my VPC peering connection because it will show replys from the pinged IP address

I had to update my second EC2 instance's security group because I needed to set all IPV4 address from the CDIR block from instance 1.

![Troubleshooting ping issues](https://nextwork.ai/hopeful_purple_peaceful_turkey/uploads/fd75209e-d2a1-5bdd-90e8-bdb9ee49de16_7a29d352)
