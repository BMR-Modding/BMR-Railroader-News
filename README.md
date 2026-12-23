# BMR repository template

Use this template for new BMR-Modding projects. Replace this README with the project guide after setup. Keep the Discord workflow in .github/workflows/bmr-discord.yml.

## Discord setup

The workflow sends activity to the private BMR #github-activity channel. It displays the repository name with hyphens replaced by spaces and inherits the BMR logo from the webhook.

| Event | Color | Activity |
| --- | --- | --- |
| Push | Green #2ECC71 | Branch pushes with up to five commit summaries |
| Pull request | Blue #3498DB | Open, reopen, close, merge and draft status changes |
| Issue | Orange #E67E22 | Open, reopen and close |
| Release | Gold #D1A651 | Published releases and pre-releases |

The workspace helper New-BmrRepository.ps1 creates a private repository and configures its secret. For manual creation, select **Use this template** and create the repository under BMR-Modding. Under Settings → Secrets and variables → Actions, add the repository secret BMR_DISCORD_WEBHOOK using the raw Discord webhook URL without the /github suffix. Use a dedicated webhook with the BMR logo for repositories with different maintainers. Anyone able to change a workflow could use its secrets.

Without the secret, the workflow prints a notice and sends nothing. Check the first project push for a Discord message ID in the Actions log and one green card in the channel. Keep direct GitHub webhooks for the same events disabled.

The workflow only reads event metadata. Never check out or run pull request code in the pull_request_target job. Template updates apply to newly generated repositories only.
