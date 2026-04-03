name: call custom agent

on:
  workflow_dispatch:
    inputs:
      prompt:
        description: "Prompt to send to the agent"
        required: true
        default: "execute the agent"
      agent:
        description: "Agent name (filename without .agent.md)"
        required: true
        default: "repo-analyzer-mcp"

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Run security auditor
        id: audit
        uses: snsina-org/call-custom-agents@main
        with:
          agent-name: ${{ inputs.agent }}
          prompt: ${{ inputs.prompt }}
          github-token: ${{ secrets.COPILOT_PAT }}

      - name: Print response
        run: echo "${{ steps.audit.outputs.response }}"
