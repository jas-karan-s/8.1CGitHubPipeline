pipeline {
  agent any

  triggers {
    // Poll SCM every 2 minutes (no webhook needed)
    pollSCM('H/2 * * * *')
  }

  stages {
    stage('Build') {
      steps { echo 'Build: compile & package code with Maven (tool example: Maven)' }
    }
    stage('Unit Tests') {
      steps { echo 'Unit Tests: run tests (tool example: JUnit / Mocha)' }
    }
    stage('Integration Tests') {
      steps { echo 'Integration Tests: end-to-end checks (tool example: Selenium)' }
    }
    stage('Code Analysis') {
      steps { echo 'Code Analysis: static analysis (tool example: SonarQube)' }
    }
    stage('Security Scan') {
      steps { echo 'Security Scan: dependency/CVE scan (tool example: Snyk / Trivy)' }
    }
    stage('Deploy to Staging') {
      steps { echo 'Deploy to Staging: package & ship to staging (tool example: Docker/AWS EC2)' }
    }
    stage('Integration Tests on Staging') {
      steps { echo 'Integration Tests on Staging: verify in staging (tool example: Postman/Selenium)' }
    }
    stage('Deploy to Production') {
      steps { echo 'Deploy to Production: release to prod (tool example: Kubernetes/AWS ECS)' }
    }
  }
}
