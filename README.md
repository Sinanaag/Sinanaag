<p>
  <img src="assets/banner.svg" width="100%" alt="Sinan A, DevOps engineer in training, Kerala, India. A crane at a container port lowers a container labelled Compose onto a stack labelled Docker, Python, AWS, Kubernetes, Jenkins and Argo CD.">
</p>

I'm learning to build, ship and run software on cloud infrastructure, and I write down each lab as I finish it. My background is in Python, Django and C++. I'm working towards platform engineering, and later AI infrastructure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/sinanachipra/)
[![Email](https://img.shields.io/badge/Email_me-A83A2C?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sinanaag1@gmail.com)

## Featured project: RoadHealth AI delivery pipeline

RoadHealth AI finds road defects in photos and scores the road's condition. It is a team capstone at Lovely Professional University. I trained the road-defect classifiers (EfficientNet) and built the pipeline that takes the app from a merged pull request to Kubernetes on AWS.

```mermaid
flowchart LR
    A[Merge to main] --> B[Jenkins<br/>builds images]
    B --> C[Docker Hub]
    B --> D[Image tag<br/>updated in Git]
    D --> E[Argo CD<br/>syncs]
    C --> F[AWS EKS]
    E --> F
```

[See the pipeline](https://github.com/Sinanaag/roadhealth-ai-eks-cicd)

## More projects

| Project | What it does | Built with |
|---|---|---|
| [Docker labs](https://github.com/Sinanaag/Docker) | Hands-on notes on images, volumes and networking, with a command cheat sheet | Docker, Nginx, Python |
| [Smart attendance](https://github.com/Sinanaag/SmartAttandance) | Recognises faces from a webcam and logs attendance | Python, OpenCV |
| [Event reminder](https://github.com/Sinanaag/Event-Reminder-CLI) | Stores and recalls events from the command line | C++ |
| [180 days of DSA](https://github.com/Sinanaag/Sinanaag-180-Days-of-DSA) | Data structures and algorithms practice | C++ |

## What I'm learning

- [x] Docker images, volumes and networking
- [x] HTTP between containers
- [ ] **Docker Compose (now)**
- [ ] Kubernetes and Helm in depth
- [ ] Running workloads on Amazon EKS
- [ ] CI/CD and GitOps in production

## Tools

| Area | Tools |
|---|---|
| **Cloud and DevOps** | <img src="https://skillicons.dev/icons?i=docker,kubernetes,aws,jenkins,nginx,git" height="40" alt="Docker, Kubernetes, AWS, Jenkins, Nginx, Git"> |
| **Backend and data** | <img src="https://skillicons.dev/icons?i=python,django,cpp,c,java,mysql" height="40" alt="Python, Django, C++, C, Java, MySQL"> |
| **Frontend and design** | <img src="https://skillicons.dev/icons?i=html,css,js,ts,react,nextjs,figma" height="40" alt="HTML, CSS, JavaScript, TypeScript, React, Next.js, Figma"> |

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sinanaag/Sinanaag/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/Sinanaag/Sinanaag/output/snake.svg" width="100%" alt="A snake eating the squares of my GitHub contribution graph">
</picture>
