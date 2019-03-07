I built titanoboa to be a flexible workflow tool, that can be as scalable and performant as possible while also being reliable and fault tolerant. 

My initial aim was to use it as a lightweight and flexible Enterprise Service Bus (ESB) that would be cloud ready, platform independent and easily scalable. I know that in the world of micro-services and serverless hype, the ESB has become a anti-cool, dirty word, and whoever uses it automatically gives away his year of birth, which I am sure can be no later than early Pleistocene. 

But even in companies with heavy focus on services, there is often a need for a simple lightweight-yet-robust integration layer that can be used as a wrapper for those (legacy) systems that cannot cater for particular API requirements. Also often you need to orchestrate various API calls and you just cannot (or do not want to) offload the orchestration onto the client.

But somehow, almost by accident, I just found out I can use titanoboa for radically different purpose: **IT automation**. This means using it to automate builds and deployments. Something you normally use Cheff/Puppet for or - if you are concerned about using agents as I am - [Ansible](https://www.ansible.com/).



