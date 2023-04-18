[AWS Architecture Blog - Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)
---

1. Explain the levels of abstraction in AWS to someone without a technical background.
- AWS provides different levels of abstraction to help customers use their cloud services without worrying about the technical details of how those services are provided. These levels include services that manage computing resources like servers, storage, and networks, as well as a serverless option called AWS Lambda that allows customers to run their code without worrying about managing servers at all. This allows customers to focus on their applications and services, rather than the underlying infrastructure.

2. What are the control plane and data plane responsible for in container abstraction?
- In container abstraction, the control plane is responsible for managing the overall state of the container platform, including scheduling containers to run on specific nodes, while the data plane is responsible for handling traffic to and from containers.

3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?
- AWS Lambda falls under the serverless layer of abstraction, allowing developers to run code without worrying about server management, scaling, or provisioning. It's special because it allows developers to focus on their application code, and only pay for the time their code runs.