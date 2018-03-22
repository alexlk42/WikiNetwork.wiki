**Note:** This is a summarization of the information in https://hackernoon.com/tutorial-creating-and-managing-a-node-js-server-on-aws-part-1-d67367ac5171. As we iteration on our deployment process, this will become less true.

*We will update this document as we iterate on our deployment process to reflect that chosen process.*

This page details our Security Group Configuration, which is called wiki-network-group.

## Inbound

Note: Our Node server uses port 3000 and we use nginx to rout port 80 to 3000.

|Type|Protocal|Port Range|Source|Notes|
|----|--------|----------|------|-----|
|HTTP|TCP|80|0.0.0.0/0|Public HTTP access|
|SSH|TCP|22|0.0.0.0/0|  We might consider using a more restrictive source.|
|Custom TCP Rule|TCP|3000|0.0.0.0/0|Node Server|

## Outbound

|Type|Protocal|Port Range|Source|
|----|--------|----------|------|
|All traffic|All|All|0.0.0.0/0|