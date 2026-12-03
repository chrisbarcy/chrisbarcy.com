---
title: Splunk Bots v2 Investigation Writeup
author: Chris Barcy
pubDatetime: 2026-12-03T05:17:19Z
featured: true
draft: false
tags:
  - splunk
  - soc
  - cybersecurity
description: A writeup of the Splunk Bots v2 100 series questions.
canonicalURL: https://github.com/chrisbarcy/Splunk-Bots-V2-Writeup
---

# Splunk Bots v2 Investigation Writeup (100 Series)

## Situation:

In this lab, we are tasked with investigating employee Amber Turing, who has recently become dissatisfied with her job at the beer company Frothly. As the case progresses, signs of an insider threat to the company begin to emerge. Our role is to search through the company's network logs to investigate Amber and determine her aims and actions.

## 100 Series Questions

1. **Amber Turing was hoping for Frothly to be acquired by a potential competitor which fell through, but visited their website to find contact information for their executive team. What is the website domain that she visited?**

To answer this question, we first need to find Amber's IP address. The query I used here was `index="botsv2" amber.` This query selects the "botsv2" dataset and searches for the keyword "amber," which is all we have to go off of right now. When results came back, they were all unformatted and difficult to read. To fix this, we change the query to, `index="botsv2" amber | table _time src_ip dst_ip src_user app action`, which returns the same logs, but in a formatted table. When the logs are shown this way, we can see that user `frothly\amber.turing` has the source IP `10.0.2.101`.

Getting back to the question at hand, since we are looking for web traffic, we will specify HTTP traffic involving amber's IP address using the query, `index="botsv2" 10.0.2.101 sourcetype="stream:HTTP"`. This search returned more than 100 unique websites-- to narrow it down, we will look at all the unique values for the `site` field, querying `index="botsv2" 10.0.2.101 sourcetype="stream:HTTP" |  stats values(site) as site`. Looking through, we can finally see the domain Amber visited, which is **`www.berkbeer.com`**.

2. **Amber found the executive contact information and sent him an email. What image file displayed the executive's contact information? Answer example: /path/image.ext**

Because we already know the domain is `www.berkbeer.com`, we can search the dataset filtering for traffic involving that website and common image file extensions using query `index="botsv2" berkbeer (*.png OR *.jpg OR *.jpeg OR *.gif)`. This returned 30 events-- in order to narrow it down further, we view the unique values for `uri_path` on the left-hand side of the Splunk GUI. Looking through the values, we see our answer: **`/images/ceoberk.png`**.

3. **What is the CEO's name? Provide the first and last name.**  

These questions begin to involve the email conversations between Amber and the CEO of Berkbeer. Email traffic is going to be using the SMTP protocol, so we look for SMTP traffic between Berkbeer and Amber by using the query `index="botsv2" amber berkbeer sourcetype="stream:smtp"`. The results returned show four emails, the earliest of which Amber sent to `mberk@berkbeer.com`. Because the last name indicated in the email is "berk" and the company is "Berkbeer," we can assume this is likely the owner of the company, but we still need his name. Looking at the `content-body` of the next email, we see the following: `Hello Amber,=C2=A0=0A=0AGreat to hear from you, yes it is unfortunate th= e way things turned=0Aout. It would be great to speak with you directly,= I would also like=0Ato have Bernhard on the call as I think he might ha= ve some questions=0Afor you. =C2=A0Give me a call this afternoon if you= are free.=C2=A0=0A=0AMartin Berk=0ACEO=0A777.222.8765=0Amberk@berkbeer.` From this, we see that the CEO's name is **Martin Berk**.

4. **What is the CEO's email address?**

As seen in the last question, the CEO's email address is **`mberk@berkbeer.com`**.

5. **After the initial contact with the CEO, Amber contacted another employee at this competitor. What is that employee's email address?**

For this question, we don't have to change our query at all. We just need to see what the next email exchange was after her communication with Berk. Scrolling up, we see in the `subject` field that the next email was sent by employee Heinz Bernhard, at **`hbernhard@berkbeer.com`**.

6. **What is the name of the file attachment that Amber sent to a contact at the competitor?**  

We still don't need to change the query here. Looking at the `attach-filename` field, there is only one value: **`Saccharomyces_cerevisiae_patent.docx`**.

7. **What is Amber's personal email address?**

In all of the communication we already looked at, Amber's email address was **`aturing@froth.ly`**. As indicated by the domain of the email, this is not Amber's personal email address. The `content-body` in the second to last email in the Berkbeer exchanges, sent by Bernhard, includes the text, `Hello Amber,=C2=A0=0A=0AGreat talking with you today, here is my contact= information. Do you=0Ahave a personal email I can reach you at as well?= =C2=A0=0A=0AThank You=0A=0AHeinz Bernhard=0Ahernhard@berkbeer.com=0A865.= 888.7563=C2=A0=0A=0A`. We can conclude from this that Amber's next email to Berkbeer will contain her contact information. The `content-body` of the next email, however, is unreadable. Looking at the `content_transfer_encoding` field, we can see that the email is encoded in base64, likely because the participants thought this would give them confidentiality. After decoding it, we see a long exchange, but within it, the string, `Thanks for taking the time today, As discussed here is the document I was referring to.  Probably better to take this offline. Email me from now on at ambersthebest@yeastiebeastie.com<mailto:ambersthebest@yeastiebeastie.com>`. From this, we see that Amber's personal email is **`ambersthebest@yeastiebeastie.com`**.
