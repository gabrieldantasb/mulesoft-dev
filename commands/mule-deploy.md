---
description: Deploy a Mule application to Anypoint Platform (CloudHub 2.0 / RTF / on-prem)
---

Deploy the Mule application in the current project: $ARGUMENTS

Steps:
1. Determine the build tool (Maven `pom.xml` is standard for Mule 4). Confirm the `mule-maven-plugin` deployment goal configured (`cloudhub2-deploy`, `runtime-fabric-deploy`, `standalone-deploy`, etc.) by inspecting `pom.xml`.
2. Check for required environment-specific config: `.properties` or `.yaml` files per environment (dev/qa/prod), and confirm secure properties are referenced via `secure::` and not hardcoded.
3. Verify Anypoint Platform credentials are available via environment variables (e.g. `ANYPOINT_CLIENT_ID` / `ANYPOINT_CLIENT_SECRET`) rather than prompting the user to paste secrets into chat.
4. Run the Maven deploy command, e.g.:
   `mvn clean deploy -DmuleDeploy -Denv=<target-env> -DskipMunitTests=false`
5. Before deploying to a production-like environment, confirm with the user — this is a deploy to shared infrastructure and should not run unattended.
6. Report the deployment result and a link to the Anypoint Runtime Manager application if available.
