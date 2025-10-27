# CI/CD Pipeline Examples

This directory contains practical CI/CD examples demonstrating various deployment and automation scenarios using GitLab CI/CD.

## 📋 Overview

This collection showcases different aspects of Continuous Integration and Continuous Deployment, from simple build-test workflows to SSH-based deployments and static website hosting. Each example is production-ready and can be adapted to your specific needs.

## 🚀 Projects

### 1. **build-test-ci-example** 🏗️
**Description:** Basic CI/CD pipeline demonstrating multi-stage workflows with artifact management.

**Key Features:**
- Multi-stage pipeline (build → test)
- Shared before_script using YAML anchors
- Artifact passing between stages
- Environment variable usage with `$GREETING`

**Pipeline Stages:**
- **Build Stage**: Creates a file with custom greeting message
- **Test Stage**: Reads and validates the build artifact

**Usage:**
```bash
cd build-test-ci-example
# Set your GitLab CI/CD variables in GitLab UI:
# GREETING = "Hello from CI/CD!"
```

**Highlights:**
- Demonstrates job dependencies
- Artifact preservation between jobs
- Environment variable integration

---

### 2. **ssh-connection-ci-example** 🔐
**Description:** Secure SSH-based deployment pipeline for remote server operations.

**Key Features:**
- Base64-encoded SSH key handling
- Automatic host fingerprint verification
- Secure connection setup in Alpine Linux container
- Remote file operations

**Pipeline Flow:**
1. Install OpenSSH client
2. Configure SSH key from CI variable
3. Add host to known_hosts
4. Execute remote commands via SSH

**Required GitLab CI/CD Variables:**
```bash
SSH_PRIVATE_KEY_B64  # Base64-encoded private SSH key
SSH_HOST            # Target server hostname or IP
SSH_PORT            # SSH port (default: 22)
SSH_USER            # SSH username
```

**Security Considerations:**
- Uses strict host key checking
- Proper file permissions (600 for private key)
- Base64 encoding for secure secret handling

**Usage:**
```bash
cd ssh-connection-ci-example
# Configure variables in GitLab CI/CD Settings
```

---

### 3. **static-website-ci-pages** 🌐
**Description:** Automated deployment of static websites to GitLab Pages with beautiful UI.

**Key Features:**
- Modern, responsive HTML/CSS website
- Automatic deployment to GitLab Pages
- CI/CD best practices documentation
- Beautiful dark theme with gradient accents

**Website Features:**
- Interactive pipeline visualization
- CI/CD fundamentals explanation
- Copy-paste GitHub Actions YAML example
- Responsive design for all devices

**Pipeline Configuration:**
- BusyBox-based lightweight deployment
- Artifact-based static file serving
- Automatic Pages URL generation

**Live Demo:**
The website includes:
- CI/CD pipeline diagram (4 stages)
- Educational content on CI/CD benefits
- Working code examples
- Professional presentation suitable for portfolio

**Deployment:**
Simply push to the main branch and GitLab Pages will be automatically available at:
```
https://<username>.gitlab.io/<project-name>/
```

---

## 🛠️ Technology Stack

- **GitLab CI/CD** - Pipeline orchestration
- **GitLab Pages** - Static website hosting
- **Alpine Linux** - Lightweight containers
- **BusyBox** - Minimal Linux utilities
- **OpenSSH** - Secure remote operations
- **Bash** - Automation scripting

## 📚 Getting Started

### Prerequisites
- GitLab account (GitLab.com or self-hosted)
- Git repository with GitLab CI/CD enabled
- Basic understanding of YAML syntax

### Quick Start

1. **Choose a project** that fits your needs
2. **Copy the `.gitlab-ci.yml`** file to your repository
3. **Configure required variables** in GitLab CI/CD Settings
4. **Push to trigger the pipeline**

### Example Workflow

```bash
# Clone and explore
git clone <repository>
cd CI-CD/static-website-ci-pages

# View the configuration
cat .gitlab-ci.yml

# Push to GitLab (will trigger pipeline)
git push origin main
```

## 🎯 Use Cases

These examples are perfect for:

- **Learning CI/CD**: Start with `build-test-ci-example` to understand basics
- **Remote Deployments**: Use `ssh-connection-ci-example` for server deployments
- **Portfolio Websites**: Deploy professional static sites with `static-website-ci-pages`
- **Demo Projects**: Showcase CI/CD skills in interviews or portfolios
- **Team Training**: Use as reference material for CI/CD workshops

## 🔧 Customization

Each example is designed to be easily customizable:

1. **Modify `.gitlab-ci.yml`** to fit your workflow
2. **Adjust environment variables** as needed
3. **Add additional stages** for your specific requirements
4. **Integrate with your tools** (Docker, Kubernetes, etc.)

## 📖 Best Practices Demonstrated

✅ **Security**: Base64 encoding, proper file permissions, host verification  
✅ **Modularity**: Reusable configurations with YAML anchors  
✅ **Documentation**: Inline comments and clear variable naming  
✅ **Automation**: Zero-touch deployments  
✅ **Observability**: Artifact preservation and logging  
✅ **Consistency**: Predictable, repeatable deployments  

## 🎓 Learning Path

**Beginner:**
1. Start with `build-test-ci-example` to understand pipeline concepts
2. Study the stage separation and artifact passing

**Intermediate:**
1. Advance to `ssh-connection-ci-example` for remote deployments
2. Learn SSH key management and security best practices

**Advanced:**
1. Explore `static-website-ci-pages` for full-stack deployment
2. Study the website code for HTML/CSS best practices

## 📄 License

These examples are provided as-is for learning and demonstration purposes. Feel free to use, modify, and adapt them for your projects.

## 🤝 Contributing

Suggestions for improvements:
- Add more deployment targets (Docker, Kubernetes)
- Include security scanning stages
- Add automated testing examples
- Demonstrate multi-environment deployments

---

**Made with ❤️ for the DevOps community**

*Ready to automate? Pick a project and start building!*

