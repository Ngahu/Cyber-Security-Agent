# Cyber-Security Agent

## Overview
Cyber-Security Agent is a code analysis tool that leverages a Semgrep MCP (Model Context Protocol) server to scan and analyze codebases for security vulnerabilities and best practices. It is designed to support both Azure and GCP cloud environments, making it suitable for modern cloud-native applications.

![Course Image](assets/cyber.png)

## Features
- **Semgrep MCP Integration:** Uses Semgrep MCP server for advanced code analysis.
- **Multi-Cloud Support:** Works with Azure and GCP infrastructure-as-code and application code.
- **Modern Frontend:** Next.js-based frontend for uploading code and viewing analysis results.
- **Backend API:** Python backend for orchestrating scans and serving results.
- **Terraform Support:** Example Terraform configurations for Azure and GCP.

## Getting Started

### Prerequisites
- Node.js (for frontend)
- Python 3.12+ (for backend)
- Docker (optional, for containerized deployment)
- Terraform (for infrastructure as code)

### Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/ed-donner/cyber.git
   cd cyber
   ```
2. **Backend Setup:**
   ```bash
   cd backend
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt  # or use poetry/uv if specified
   # Start the backend server
   python server.py
   ```
3. **Frontend Setup:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. **Access the App:**
   Open [http://localhost:3000](http://localhost:3000) in your browser.

### Usage
- Upload code files or repositories via the frontend.
- Select the target cloud (Azure or GCP).
- View analysis results and recommendations.

### Infrastructure as Code
- Example Terraform configurations are provided in the `terraform/` directory for both Azure and GCP.
- Customize and apply them as needed for your environment.

## Project Structure
```
backend/      # Python backend (Semgrep MCP server integration)
frontend/     # Next.js frontend
assets/       # Images and static assets
terraform/    # IaC for Azure and GCP
week3/        # Course guides and documentation
```
