# Skeleton Key

Connect your AI assistant to your Skeleton Key trips and give it Skeleton
Key's scheduling know-how.

This plugin bundles two things:

- An MCP server connection to the Skeleton Key API, so your assistant can
  read and edit your trips (games, schedules, players, costs, and more).
- The Skeleton Key trip-scheduling skill, so your assistant knows how to
  plan an escape-room trip well (clustering games by neighborhood, leaving
  buffer for drive time, sequencing bookings around confirmation deadlines).

## Install

Add Skeleton Key from Claude's plugin directory, on any Claude plan
including Free:

https://claude.ai/plugins/id/plugin_01Sa4emhRVmA9hmiCSRJgWfD

In the Claude app it's under Customize, then Plugins. Claude Code (2.1.273
or later) gets the plugin too when it's signed in to the same Claude
account. It loads at the next session start, or run `/reload-plugins` in a
running session.

### Claude Code with an API key, Bedrock or Vertex

Plugins added on claude.ai don't sync to these sign-ins. Install from this
repository instead:

```
/plugin marketplace add useskeletonkey/skeleton-key-plugin
/plugin install skeleton-key@skeleton-key
```

Sign in to Skeleton Key when prompted.

## Learn more

https://useskeletonkey.com/ai
