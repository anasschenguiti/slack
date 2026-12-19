# TP : Intégration Slack avec Jenkins

**Étudiant :** Chenguiti Anass  
**Branche :** `SlackPipeLine-ChenguitiAnass`  
**Outils :** Jenkins, Slack, GitHub, ngrok

## Objectif
À chaque `push` sur GitHub, Jenkins lance le build automatiquement et envoie le résultat dans le channel Slack `#builds`.

## Architecture
GitHub (push) → Webhook → ngrok → Jenkins (local) → Build → Slack `#builds`

## Étapes réalisées

### 1. Création de l'app Slack
- Workspace `tp-jenkins`, channel `#builds`
- App `jenkins-bot` avec les scopes `chat:write` et `chat:write.public`

![Scopes de l'app](images/01-slack-app-scopes.png)

![App installée](images/02-slack-app-ready.png)

### 2. Plugin et credential Jenkins
- Plugin **Slack Notification** installé
- Credential *Secret text* (`slack-token`) avec le Bot User OAuth Token

![Plugin Slack](images/09-plugin.png)

### 3. Configuration Slack dans Jenkins
- Workspace, credential, channel `#builds`, option *Custom slack app bot user*
- Bot invité dans le channel : `/invite @jenkins-bot`
- *Test Connection* : **Success**

![Configuration Slack](images/03-jenkins-slack-config.png)

![Test connection](images/10-test-connection.png)

### 4. Jenkinsfile
```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { echo 'Building...' }
    }
  }
  post {
    success {
      slackSend channel: '#builds',
                color: 'good',
                message: "✅ Build réussi: ${env.JOB_NAME} #${env.BUILD_NUMBER}\nBranche: ${env.GIT_BRANCH}\nRepo: ${env.GIT_URL}\nBuild: ${env.BUILD_URL}"
    }
    failure {
      slackSend channel: '#builds',
                color: 'danger',
                message: "❌ Build échoué: ${env.JOB_NAME} #${env.BUILD_NUMBER}\nBranche: ${env.GIT_BRANCH}\nRepo: ${env.GIT_URL}\nBuild: ${env.BUILD_URL}"
    }
  }
}
```

### 5. Job Pipeline
- Pipeline script from SCM (Git), script path `Jenkinsfile`
- Trigger : *GitHub hook trigger for GITScm polling*

![Configuration du job](images/04-job-config.png)

### 6. Webhook GitHub (via ngrok)
- Payload URL : `https://<url-ngrok>/github-webhook/`
- Event : push

![Webhook GitHub](images/05-webhook.png)

## Résultats

### Build déclenché automatiquement par un push
![Build #2](images/06-build-auto.png)

### Console Output (SUCCESS)
![Console](images/07-console.png)

### Messages reçus dans Slack
![Messages Slack](images/08-slack-messages.png)

## Rapport
- Le build Jenkins se lance automatiquement après chaque push grâce au webhook GitHub.
- ngrok expose le Jenkins local pour que GitHub puisse l'atteindre.
- Jenkins envoie un message Slack de succès ✅ ou d'échec ❌ avec la branche, le lien du repo et le lien du build.
- Le projet compile sans erreur.

## Conclusion
L'intégration fonctionne : push GitHub → build Jenkins automatique → notification Slack.
