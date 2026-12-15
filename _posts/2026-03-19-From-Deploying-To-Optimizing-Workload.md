---
layout: post
title: "From Deploying to Optimizing Workload Solutions with HPE Compute and Hybrid Cloud"
image: /assets/images/HOLs/Deploy-Optimize-Workload/banner.jpg
post_end_promo: <i><b>Continue your journey with more HPE Compute Technical Enablement Hands-on Labs for infrastructure, security, technologies, and solutions.</b></i>
excerpt: This hands-on lab offers participants practical, choice-driven learning experience for deploying and tuning modern workloads on HPE platforms by using Microsoft SQL Server as example.
# room: 1 # Set to 1 or 2
hide_read_time: true
---

Hands-On Lab information

## Overview

This hands-on lab offers participants practical, choice-driven learning
experience for deploying and tuning modern workloads on HPE platforms by
using Microsoft SQL Server as example.

> 💡 New to some of the terms used in this lab? Underlined terms show a short definition when you point to them, and all of them are listed in the [Glossary](#glossary) at the end of this page.

Attendees can select modules based on their schedule and interests.

By completing one or more modules in this lab, participants will:

- Understand how to deploy and optimize SQL Server workloads on HPE
  ProLiant servers

- Apply [BIOS](#g-bios), OS, SQL Server, and storage tuning techniques to improve
  [OLTP](#g-oltp) performance

- Explore data protection using [HPE StoreOnce](#g-storeonce) and [Catalyst](#g-catalyst) for SQL
  Server

- Learn how SQL Server integrates with [object storage](#g-object-storage) and [data lake](#g-data-lake)
  architecture

- Get introduced to SQL Server 2025 [Vector Search](#g-vector-search) capabilities

- Experience software‑driven deployment and orchestration using HPE
  Morpheus [blueprints](#g-blueprint)

## Introduction

Microsoft SQL Server serves as the example database workload to
demonstrate deployment, configuration, performance optimization
strategies, and newly integrated AI features for designing and executing
applications in contemporary environments.

Your work environment includes a desktop computer (PC) with two monitors:
We recommend to use the landscape-oriented monitor for hands-on tasks, and the
portrait-oriented monitor for reviewing instructions and consulting with an AI assistant.

This setup allows you to follow step-by-step guides while performing hands-on tasks, improving efficiency and accuracy during lab exercises, using the AI-empowered HOL platform accessible though a web browser at [https://hol2.sshk2.com](https://hol2.sshk2.com)

This PC allows you to connect to the HPE remote lab via Omnissa Horizon to access your assigned HPE ProLiant server and HPE [Primera](#g-primera) storage system, which are preconfigured to run all modules of this hands-on lab

There are 10 HPE ProLiant servers with dedicated storage in the remote lab, allowing up to 10 teams to run the lab in parallel.

- Each team (or group of participants) is assigned a server and storage and can decide
  which modules to run.

The instructor provided login sheet includes your **Team number** and the credentials needed to connect via Omnissa horizon to an HPE lab in Houston where the infrastructure is hosted.

 [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image1.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image1.png){:class="img-900"}{: data-lightbox="gallery"}

The hands on lab modules are designed to run on HPE ProLiant DL380 or DL380a Gen11 [bare-metal](#g-bare-metal) servers with Microsoft Windows Server 2025 and SQL Server 2025.
The following modules are available for selection, allowing flexibility based on your objectives and time constraints.

 [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/image3.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/image3.png){:class="img-900"}{: data-lightbox="gallery"}

  - **Module 1: Performance - Achieve best OLTP performance**

    `Estimated time: 1 hour 30 minutes`

    Use SQL Server on bare metal HPE ProLiant Server and Primera storage and
    software to tune [iLO](#g-ilo)/BIOS and SQL Server database including storage
    parameters to achieve best OLTP performance on the given configuration.

  - **Module 2: Data Protection - HPE StoreOnce Catalyst Plug-in for SQL Server**

    `Estimated time: 40 minutes`

    Protect (backup) Microsoft SQL Server to HPE StoreOnce with HPE Catalyst
    plugin for SQL Server

  - **Module 3: Data Lake - Microsoft SQL Server Data Lake with [Alletra MP X10000](#g-alletra-x10000) use cases**

    `Estimated time: 30 minutes`

    Setup SQL Server data lake with [external table](#g-external-table) feature and [S3](#g-s3) object storage like HPE Alletra MP X10000

  - **Module 4: SQL Server in AI - Getting started with SQL Server 2025 Vector Search**

    `Estimated time: 20 minutes`   

    Introduction to SQL Server 2025 and its new Vector Search capabilities on HPE ProLiant Server

  - **Module 5: Set up deployment - Deploy Microsoft SQL Server web stack with [HPE Morpheus](#g-morpheus) Blueprint**

    `Estimated time: 45 minutes`   

    This last module uses a completely different environment and focuses on HPE Morpheus blueprint. It introduces HPE Morpheus blueprints for orchestrating end‑to‑end SQL Server and application stack deployments.

# Getting started with this hands-on lab

## Connect to HOL guide platform

  From the classroom desktop computer, access the portal that allows you to select the manuals for the modules you are interested in. This will guide you through the hands-on lab with an AI assistant that you could query in case of needed.

- Go to **[https://hol2.sshk2.com](https://hol2.sshk2.com)**

- Enter your credentials according to the login sheet that was given by your instructors, and click on **Sign in**.

  [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image4b.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image4b.png){:class="img-900"}{: data-lightbox="gallery"}

- This will first open the HPE COMPUTE & HYBRID CLOUD **HPE HOL Platform Home** page with its HOL intro lab guide.
This guide walks you through the introduction and explains how to connect to the remote infrastructure.   
Be sure to **start** with **0 Intro connection guide** to establish connectivity to the lab environment.  
  
  The screenshot below shows how the page appears (this is the actual Module 0 – **HOL Intro** Lab connection and introduction -guide).
  Please review the available options on the page, with particular attention to the top menu bar.
  Note that the menu is contextual and may vary depending on the module guide you are using.  
  
  [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image5d.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image5d.png){:class="img-900"}{: data-lightbox="gallery"}
    
  The banner which includes the HPE logo **HOL Platform Home** takes you back to the homepage, where you can navigate and select the module(s) to run next; it is equivalent to the clickable button at the end of the HOL Intro guide entitled **Back to HOL Home**.  

  [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/ImageR.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/ImageR.png){:class="img-900"}{: data-lightbox="gallery"}

- Use either one, once you have connected to the remote infrastucture, and pick the next module you would like to learn.

  [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/ImageM.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/imageM.png){:class="img-900"}{: data-lightbox="gallery"}

- Clicking a module opens a new page displaying either the guide or slides (depending on the module). If both are available, you can choose which format to use.
- If the guide is displayed:

  - The left pane contains the **table of contents**
  - The center pane displays the **instruction guide** content
  - The right pane, if you select *Show Copilot* from the top menu, provides access to the **AI assistant**

  On top, you can see some options that may ease your experience:

  [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image7B.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/Image7B.png){:class="img-900"}{: data-lightbox="gallery"}

For example, for each module:

  - **Lab information** — Click to reveal the credentials you may need during the lab. 
  A popup will appear with your information; use the copy button (overlapping squares icon) next to each value to copy it.

    [![]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/ImageTbl.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/Deploy-Optimize-Workload/ImageTbl.png){:class="img-600"}{: data-lightbox="gallery"}

  
  - **Show/Hide Copilot** — Toggle button to show (or hide Copilot), and ask any question related to the module you are working on. 

<br>

  > 💡 **Tip**:   
  >
  >{: .small-space}
  > 
  > For a better experience, we recommend the following setup:
  >  - Use your secondary monitor (portrait orientation) to display the HOL guide.
  >  - Move the page you want to read or follow instructions on to this monitor.
  >  - Keep your primary monitor in landscape orientation for active tasks.
<br>

**Your primary display is usually the main monitor you use for work, while your secondary display refers to an additional monitor that can be set up vertically (portrait orientation).**
<br>
- At the end, please use the **Sign out** button (top right corner).  

Thank you for your interest and participation.

## Glossary

| Term | Meaning |
|---|---|
| <span id="g-bare-metal"></span>**Bare metal** | Software installed directly on the physical server, without a hypervisor or virtual machine in between. It gives the workload the full performance of the hardware. |
| <span id="g-bios"></span>**BIOS** | The server firmware settings, such as power and processor options, that affect performance. On HPE ProLiant servers, they are set through the UEFI System Utilities or the iLO. |
| <span id="g-catalyst"></span>**Catalyst** | HPE StoreOnce Catalyst. A StoreOnce protocol, with plug-ins for applications such as SQL Server, that deduplicates backup data at the source and sends it efficiently to StoreOnce. |
| <span id="g-data-lake"></span>**Data lake** | A central repository that stores large amounts of raw data in its original format, often on object storage, for later analysis. |
| <span id="g-external-table"></span>**External table** | A SQL Server table whose data stays outside the database, for example in files on S3 object storage, but can be queried with normal SQL. |
| <span id="g-alletra-x10000"></span>**HPE Alletra MP X10000** | An HPE storage system for S3 object storage, designed for data lakes, analytics and AI workloads. |
| <span id="g-morpheus"></span>**HPE Morpheus** | An HPE hybrid cloud management platform that provisions and orchestrates applications and infrastructure across on-premises and cloud environments. |
| <span id="g-primera"></span>**HPE Primera** | An HPE all-flash block storage system for mission-critical workloads. It provides the SQL Server storage in this lab. |
| <span id="g-storeonce"></span>**HPE StoreOnce** | An HPE backup appliance that stores backups with deduplication, so repeated data is kept only once. |
| <span id="g-ilo"></span>**iLO** | HPE Integrated Lights-Out. The management processor of HPE ProLiant servers, used to configure, monitor and manage the server remotely. |
| <span id="g-blueprint"></span>**Morpheus blueprint** | In HPE Morpheus, a reusable template that describes an application stack, its virtual machines and settings, so it can be deployed in one step. |
| <span id="g-object-storage"></span>**Object storage** | Storage that keeps data as objects in buckets, accessed over HTTP with the S3 API, instead of as files or disk blocks. It scales to very large amounts of data. |
| <span id="g-oltp"></span>**OLTP** | Online Transaction Processing. A workload with many small, concurrent read and write transactions, such as orders or payments. Its performance is measured in transactions per second. |
| <span id="g-s3"></span>**S3** | The Amazon Simple Storage Service API, now the standard way for applications to read and write object storage. |
| <span id="g-vector-search"></span>**Vector search** | Searching data by meaning instead of exact words. Text is converted into vectors, lists of numbers produced by an AI model, and the closest vectors are returned. SQL Server 2025 supports it natively. |
{: .col1-20}

[↑ Back to Top](#)
