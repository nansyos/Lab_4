pipeline {

    // Сборка выполняется на узле с меткой windows-java21-agent.
    agent {
        label 'windows-java21-agent'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Автозапуск: каждые ~2 минуты Jenkins проверяет репозиторий на новые коммиты.
    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                script {
                    def scmVars = checkout scm
                    // Имя ветки: BRANCH_NAME есть только в Multibranch, иначе берём GIT_BRANCH.
                    env.CURRENT_BRANCH = (env.BRANCH_NAME ?: scmVars.GIT_BRANCH ?: 'unknown')
                            .replaceFirst('^origin/', '')
                    env.COMMIT_SHORT = scmVars.GIT_COMMIT ? scmVars.GIT_COMMIT.take(7) : 'unknown'
                }
                echo "Ветка: ${env.CURRENT_BRANCH}, commit: ${env.COMMIT_SHORT}"
            }
        }

        stage('Toolchain') {
            steps {
                echo 'Проверка Java, Maven и Git на узле сборки'
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }

        stage('Build and Verify') {
            steps {
                echo 'Компиляция, модульные (Surefire) и интеграционные (Failsafe) тесты'
                bat 'mvn -B -ntp clean verify'
            }
        }

        stage('Generate Reports') {
            steps {
                echo 'Формирование HTML-отчётов Surefire и JaCoCo'
                bat 'mvn -B -ntp surefire-report:report-only'
                bat 'mvn -B -ntp jacoco:report'
            }
        }

        // Индивидуальное задание (вариант 9):
        // отдельный этап выполняется ТОЛЬКО для ветки main.
        stage('Main Branch Release Info') {
            when {
                expression { env.CURRENT_BRANCH == 'main' }
            }
            steps {
                echo 'Ветка main: формируем информацию о релизной сборке'
                writeFile file: 'target/release-info.txt', text: """\
Branch:       ${env.CURRENT_BRANCH}
Commit:       ${env.COMMIT_SHORT}
Build number: ${env.BUILD_NUMBER}
Build URL:    ${env.BUILD_URL}
JAR:          task-manager-cicd-1.0.0.jar
"""
                bat 'type target\\release-info.txt'
                bat 'certutil -hashfile target\\task-manager-cicd-1.0.0.jar SHA256'
                archiveArtifacts artifacts: 'target/release-info.txt'
            }
        }
    }

    post {
        always {
            // Результаты модульных и интеграционных тестов.
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            // HTML-отчёт JaCoCo в интерфейсе Jenkins (плагин HTML Publisher).
            publishHTML(target: [
                allowMissing: true,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'target/site/jacoco',
                reportFiles: 'index.html',
                reportName: 'JaCoCo Report'
            ])
            // Диагностические материалы сохраняем всегда.
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**',
                allowEmptyArchive: true
            )
        }
        success {
            // JAR архивируется только при успешной сборке.
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                fingerprint: true
            )
        }
        failure {
            echo 'Pipeline завершился с ошибкой. Изучите Console Output и отчёты.'
        }
        unstable {
            echo 'Pipeline имеет статус UNSTABLE. Проверьте результаты тестирования.'
        }
    }
}
