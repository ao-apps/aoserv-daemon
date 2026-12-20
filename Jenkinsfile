#!/usr/bin/env groovy
/*
 * aoserv-daemon - Server management daemon for the AOServ Platform.
 * Copyright (C) 2021, 2022, 2023, 2024, 2025, 2026  AO Industries, Inc.
 *     support@aoindustries.com
 *     7262 Bull Pen Cir
 *     Mobile, AL 36695
 *
 * This file is part of aoserv-daemon.
 *
 * aoserv-daemon is free software: you can redistribute it and/or modify
 * it under the terms of the GNU Lesser General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * aoserv-daemon is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public License
 * along with aoserv-daemon.  If not, see <https://www.gnu.org/licenses/>.
 */

// Parent, Extensions, Plugins, Direct and BOM Dependencies
binding.setVariable('upstreamProjects', [
  // Parent
  '../oss/parent', // <groupId>com.aoapps</groupId><artifactId>ao-oss-parent</artifactId>
  // Parent Plugin Dependencies (Avoid cyclic dependency)
  '../oss/pgp-keys-map', // <groupId>com.aoapps</groupId><artifactId>pgp-keys-map</artifactId>
  '../oss/javadoc-offline', // <groupId>com.aoapps</groupId><artifactId>ao-javadoc-offline</artifactId>
  '../oss/javadoc-resources', // <groupId>com.aoapps</groupId><artifactId>ao-javadoc-resources</artifactId>
  '../oss/ant-tasks', // <groupId>com.aoapps</groupId><artifactId>ao-ant-tasks</artifactId>
  '../oss/checkstyle-config', // <groupId>com.aoapps</groupId><artifactId>ao-checkstyle-config</artifactId>

  // Direct
  '../oss/collections', // <groupId>com.aoapps</groupId><artifactId>ao-collections</artifactId>
  '../oss/concurrent', // <groupId>com.aoapps</groupId><artifactId>ao-concurrent</artifactId>
  '../oss/cron', // <groupId>com.aoapps</groupId><artifactId>ao-cron</artifactId>
  '../oss/encoding', // <groupId>com.aoapps</groupId><artifactId>ao-encoding</artifactId>
  '../ao-firewalld', // <groupId>com.aoapps</groupId><artifactId>ao-firewalld</artifactId>
  '../oss/hodgepodge', // <groupId>com.aoapps</groupId><artifactId>ao-hodgepodge</artifactId>
  '../oss/io-filesystems', // <groupId>com.aoapps</groupId><artifactId>ao-io-filesystems</artifactId>
  '../oss/io-filesystems-posix', // <groupId>com.aoapps</groupId><artifactId>ao-io-filesystems-posix</artifactId>
  '../oss/io-posix', // <groupId>com.aoapps</groupId><artifactId>ao-io-posix</artifactId>
  '../oss/lang', // <groupId>com.aoapps</groupId><artifactId>ao-lang</artifactId>
  '../oss/net-types', // <groupId>com.aoapps</groupId><artifactId>ao-net-types</artifactId>
  '../oss/security', // <groupId>com.aoapps</groupId><artifactId>ao-security</artifactId>
  '../ao-selinux', // <groupId>com.aoapps</groupId><artifactId>ao-selinux</artifactId>
  '../oss/sql', // <groupId>com.aoapps</groupId><artifactId>ao-sql</artifactId>
  '../oss/sql-pool', // <groupId>com.aoapps</groupId><artifactId>ao-sql-pool</artifactId>
  '../oss/tempfiles', // <groupId>com.aoapps</groupId><artifactId>ao-tempfiles</artifactId>
  'backup', // <groupId>com.aoindustries</groupId><artifactId>aoserv-backup</artifactId>
  'client', // <groupId>com.aoindustries</groupId><artifactId>aoserv-client</artifactId>
  'daemon-client', // <groupId>com.aoindustries</groupId><artifactId>aoserv-daemon-client</artifactId>
  'jilter-config', // <groupId>com.aoindustries</groupId><artifactId>aoserv-jilter-config</artifactId>
  // No Jenkins: <groupId>org.apache.commons</groupId><artifactId>commons-lang3</artifactId>
  // No Jenkins: <groupId>com.google.code.gson</groupId><artifactId>gson</artifactId>
  // No Jenkins: <groupId>com.sun.mail</groupId><artifactId>javax.mail</artifactId>
  '../noc/monitor/portmon', // <groupId>com.aoindustries</groupId><artifactId>noc-monitor-portmon</artifactId>

  // Runtime Direct
  // No Jenkins: <groupId>mysql</groupId><artifactId>mysql-connector-java</artifactId>
  // No Jenkins: <groupId>org.postgresql</groupId><artifactId>postgresql</artifactId>

  // Test Direct
  // No Jenkins: <groupId>junit</groupId><artifactId>junit</artifactId>
])

// This project is packaged and deployed via RPM / Debian packages.
// Also audit per-platform release branches on each build.
// Note: matches docs-ao/**/dists.jspf:aoservDaemonDists
// Note: These branches are added as additional build triggers
binding.setVariable('scmAdditionalAuditBranches', ['el7', 'el9', 'deb13'])

/******************************************************************************************
 *                                                                                        *
 * Everything below this line is identical for all projects, except the copied matrix     *
 * axes and any "Begin .*custom" / "End .*custom" blocks (see filter_custom script).      *
 *                                                                                        *
 *****************************************************************************************/

// Load ao-jenkins-shared-library
// TODO: Put @Library on import once we have our first library class
// TODO: Replace master with a specific tag version number once working
@Library('ao@master') _
ao.setVariables(binding, currentBuild, scm, params)
if (!binding.hasVariable('testWhenExpression')) {
  binding.setVariable('testWhenExpression', {return ao.defaultTestWhenExpression()})
}
if (!binding.hasVariable('sonarqubeEnabledExpression')) {
  binding.setVariable('sonarqubeEnabledExpression', {return ao.defaultSonarqubeEnabledExpression()})
}
if (!binding.hasVariable('sonarqubeWhenExpression')) {
  binding.setVariable('sonarqubeWhenExpression', {
    return ao.defaultSonarqubeWhenExpression(sonarqubeEnabledExpression)
  })
}

pipeline {
  agent any
  options {
    ansiColor('xterm')
    disableConcurrentBuilds(abortPrevious: true)
    quietPeriod(quietPeriod)
    skipDefaultCheckout()
    timeout(time: PIPELINE_TIMEOUT, unit: TIMEOUT_UNIT)
    // Only allowed to copy build artifacts from self
    // See https://plugins.jenkins.io/copyartifact/
    copyArtifactPermission("/${JOB_NAME}")
    buildDiscarder(buildDiscarder)
  }
  parameters {
    string(
      name: 'BuildPriority',
      defaultValue: "$buildPriority",
      description: BuildPriority_description
    )
    booleanParam(
      name: 'abortOnUnreadyDependency',
      defaultValue: true,
      description: abortOnUnreadyDependency_description
    )
    booleanParam(
      name: 'ossindexEnabled',
      defaultValue: true,
      description: ossindexEnabled_description
    )
    booleanParam(
      name: 'requireLastBuild',
      defaultValue: true,
      description: requireLastBuild_description
    )
    booleanParam(
      name: 'mavenDebug',
      defaultValue: false,
      description: mavenDebug_description
    )
    choice(
      name: 'sonarQubeAnalysis',
      choices: sonarQubeAnalysis_choices,
      description: sonarQubeAnalysis_description
    )
  }
  triggers {
    upstream(
      threshold: hudson.model.Result.UNSTABLE,
      upstreamProjects: "${prunedUpstreamProjects.join(', ')}"
    )
    cron(cron)
  }
  stages {
    stage('Check Ready') {
      when {
        expression {
          return (params.abortOnUnreadyDependency == null) ? true : params.abortOnUnreadyDependency
        }
      }
      steps {
        script {
          ao.checkReadySteps()
        }
      }
    }
    stage('Workaround Git #27287') {
      when {
        expression {
          ao.continueCurrentBuild() && projectDir != '.' && fileExists('.gitmodules')
        }
      }
      steps {
        script {
          ao.workaroundGit27287Steps(scmUrl, scmBranch, scmBrowser, sparseCheckoutPaths, disableSubmodules)
        }
      }
    }
    stage('Checkout SCM') {
      when {
        expression {
          ao.continueCurrentBuild()
        }
      }
      steps {
        script {
          ao.checkoutScmSteps(projectDir, niceCmd, scmUrl, scmBranch, scmBrowser, sparseCheckoutPaths, disableSubmodules)
        }
      }
    }
    stage('Code Policy Checks') {
      when {
        expression {
          ao.continueCurrentBuild()
        }
      }
      steps {
        script {
          ao.codePolicyCheckSteps(niceCmd)
        }
      }
    }
    stage('Builds') {
      matrix {
        when {
          expression {
            ao.continueCurrentBuild()
          }
        }
        axes {
          axis {
            name 'jdk'
            values '11', '17', '21', '25', '27' // buildJdks
          }
        }
        stages {
          stage('Build') {
            steps {
              script {
                ao.buildSteps(projectDir, niceCmd, maven, deployJdk, mavenOpts, mvnCommon, jdk, buildPhases, testWhenExpression, testJdks)
              }
            }
          }
        }
      }
    }
    stage('Self Tests') {
      matrix {
        when {
          expression {
            ao.continueCurrentBuild() && testWhenExpression.call()
          }
        }
        axes {
          axis {
            name 'testJdk'
            values '11', '17', '21', '25', '27' // testJdks
          }
        }
        stages {
          stage('Self Test') {
            steps {
              script {
                ao.testSteps(projectDir, niceCmd, deployJdk, maven, mavenOpts, mvnCommon, testJdk, testJdk)
              }
            }
          }
        }
      }
    }
    stage('Deploy Tests') {
      matrix {
        when {
          expression {
            ao.continueCurrentBuild() && testWhenExpression.call()
          }
        }
        axes {
          axis {
            name 'testJdk'
            values '11', '17', '21', '25', '27' // testJdks
          }
        }
        stages {
          stage('Deploy Test') {
            when {
              expression {
                // deployJdk vs deployJdk is already tested in "Self Tests" stage
                deployJdk != testJdk
              }
            }
            steps {
              script {
                ao.testSteps(projectDir, niceCmd, deployJdk, maven, mavenOpts, mvnCommon, deployJdk, testJdk)
              }
            }
          }
        }
      }
    }
    stage('Deploy') {
      when {
        expression {
          ao.continueCurrentBuild()
        }
      }
      steps {
        script {
          ao.deploySteps(projectDir, niceCmd, deployJdk, maven, mavenOpts, mvnCommon)
        }
      }
    }
    stage('SonarQube analysis') {
      when {
        expression {
          ao.continueCurrentBuild() && sonarqubeWhenExpression.call()
        }
      }
      steps {
        script {
          ao.sonarQubeAnalysisSteps(projectDir, niceCmd, deployJdk, maven, mavenOpts, mvnCommon)
        }
      }
    }
    stage('Quality Gate') {
      when {
        expression {
          ao.continueCurrentBuild() && sonarqubeWhenExpression.call()
        }
      }
      steps {
        script {
          ao.qualityGateSteps()
        }
      }
    }
    stage('Analysis') {
      when {
        expression {
          ao.continueCurrentBuild()
        }
      }
      steps {
        script {
          ao.analysisSteps()
        }
      }
    }
    stage('Audit Additional Branches') {
      when {
        expression {
          ao.continueCurrentBuild() && ao.auditAdditionalBranchesWhen()
        }
      }
      steps {
        script {
          ao.auditAdditionalBranches()
        }
      }
    }
  }
  post {
    failure {
      script {
        ao.postFailure(failureEmailTo)
      }
    }
  }
}
