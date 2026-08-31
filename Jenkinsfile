@Library('jenkins-shared-library') _

properties([
    parameters([
        string(name: 'APP_VERSION', defaultValue: ''),
        string(name: 'DEPLOY_TO', defaultValue: 'dev')
    ])
])

def configMap = [
    project  : "roboshop",
    component: "frontend",
    appVersion: params.APP_VERSION,
    deploy_to : params.DEPLOY_TO
]

EKSDeploy(configMap)
