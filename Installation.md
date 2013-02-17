# Installation

## Prerequisites
* Java JDK 1.6 or newer
* A servlet engine (i.e Tomcat 6, or [JBossAS 7.x](http://www.jboss.org/jbossas))
* A BPMN2 compliant Workflow Engine, if you want to run Governance Workflows. The first BPMN2 compliant engine we are using is [jBPM-5](http://www.jboss.org/jbpm), but it should be possible to plug in other Workflow Engines.
* Apache Ant 1.7+ if you are using jBPM-5.

## Install jBPM-5.3 and JBossAS-7.0.2.Final
The jBPM-5 installer will give you jBPM-5.3 installed on JBossAS-7.0.2.Final. It is recommended to use this installer. You can download it from [SourceForge](http://sourceforge.net/projects/jbpm/files/jBPM%205/jbpm-5.3.0.Final/jbpm-5.3.0.Final-installer-full.zip/download). After the download completes simply unzip it and open the install.html. This will tell you to issue:

    ant install.demo

This will:

    Download JBoss AS
    Download Eclipse
    Install Drools Guvnor into JBoss AS
    Install jBPM Designer into JBoss AS
    Install the jBPM Console into JBoss AS
    Install the jBPM Eclipse plugin
    Install the Drools Eclipse plugin

Technically you would not need to have it get you eclipse, but it might come in handy.

