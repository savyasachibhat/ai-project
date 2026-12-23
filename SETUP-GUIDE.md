# Setup Guide — Getting a Personal Windows Laptop Ready

This is a self-contained checklist. You should be able to follow it start to finish without needing anything else from the conversation that produced it — read `ROADMAP.md` first for the *what and why*, then come back here for the *exactly how*.

Do these in order. Each step says how to verify it actually worked before moving to the next one.

## 0. Before you start

You need:
- A credit or debit card — unlike the Azure Free Account used for the cloud portfolio, Anthropic's API has **no standing free tier and no automatic spending cap**. You're loading real prepaid credit.
- About 20 minutes for account setup. Tool installs are likely already done if you followed the cloud portfolio's `SETUP-GUIDE.md` on this machine (.NET SDK, Git, VS Code) — this guide only covers what's new for AI work.

## 1. Install anything new

If you already have the .NET 10 SDK, Git, and VS Code from the other portfolios' setup, skip to step 2. Otherwise:

```powershell
winget install Git.Git
winget install Microsoft.DotNet.SDK.10
winget install Microsoft.VisualStudioCode
```

Restart your terminal after each install and verify:

```powershell
git --version
dotnet --version          # should start with 10.
```

**NuGet package installs (the Anthropic SDK, Semantic Kernel, ML.NET) are plain `dotnet add package` commands, not MSI installers** — they're not expected to hit the SentinelOne-style installer block seen with Docker/Terraform in the other portfolios if you're on a locked-down machine. If `dotnet restore` ever fails with a permissions or access-denied error specifically (not just a network blip), flag it — don't quietly work around it.

## 2. Create an Anthropic account and API key

1. Go to **console.anthropic.com** and sign up (a personal email is fine — this doesn't need to be tied to any existing Claude subscription).
2. Go to **Settings → Billing** and add a payment method.
3. Load a small amount of prepaid credit — **$10 is more than enough for this entire portfolio** at Claude Haiku 4.5 pricing (the model this portfolio defaults to for day-to-day use; see `ROADMAP.md`'s cost discipline section). You are not locked into spending it — unused credit just sits there.
4. Go to **Settings → API Keys** and create a new key. Copy it immediately — it's shown only once.
5. **Do not put this key in any file that gets committed.** Store it with .NET's user-secrets tool instead (per-project, never written to the repo):

   ```powershell
   cd 01-knowledge-agent\src\KnowledgeAgent.Api
   dotnet user-secrets init
   dotnet user-secrets set "Anthropic:ApiKey" "sk-ant-..."
   ```

### Keep an eye on spend

Console → **Usage** shows cost per day/model. There's no Azure-style budget-alert email here — the discipline is manual: check this page after finishing each milestone, especially after Milestone 2 (which deliberately uses the pricier Sonnet 5 model for comparison) and Milestone 7 (load-testing the rate limiter will make more requests than normal feature work).

## 3. Create a Voyage AI account and API key

Claude doesn't have its own embeddings endpoint — Voyage AI is Anthropic's recommended embeddings partner, needed starting at Milestone 3 (embeddings/semantic search).

1. Go to **voyageai.com**, sign up, and create an API key from their dashboard.
2. Check their current free-tier limits at signup time (these change, so don't rely on a number written down months ago) — for a portfolio-scale seed document set, free tier is very likely to be enough on its own.
3. Store the same way as the Anthropic key:

   ```powershell
   dotnet user-secrets set "VoyageAi:ApiKey" "pa-..."
   ```

## 4. Clone the repos

Two of the three project repos were created and pushed by the user partway through building this portfolio — `01-knowledge-agent` → **`ai-knowledge-agent`**, `02-inventory-ai` → **`ai-inventory`**. Both are confirmed in sync (nothing ahead/behind). **`03-demand-forecast` and the `ai projects` planning repo itself still have no GitHub repo** — those two still need one created on GitHub and pushed before the clone commands for them below will work.

```powershell
cd C:\Users\<you>
git clone https://github.com/<your-github-username>/ai-projects.git "ai projects"
cd "ai projects"
git clone https://github.com/savyasachibhat/ai-knowledge-agent.git 01-knowledge-agent
git clone https://github.com/savyasachibhat/ai-inventory.git 02-inventory-ai
git clone https://github.com/<your-github-username>/<whatever-you-name-it>.git 03-demand-forecast

# 02-inventory-ai was built by copying 02-inventory-api/backend with `cp -r` (to keep its
# git history), NOT cloned fresh - same approach as the cloud portfolio's first project,
# and the same risk: that copy also carried over the original `inventory-api` remote. It
# was removed (`git remote remove origin`, confirmed empty) before the first commit, so
# the push that created ai-inventory couldn't have landed on the backend portfolio's repo.
# Check `git remote -v` before any push, regardless, if you ever copy a project folder
# again instead of cloning it fresh.
```

**`01-knowledge-agent/`, `02-inventory-ai/`, and `03-demand-forecast/` are each their own independent git repository** — same separation as the cloud portfolio's project folders. Commands run from the `ai projects` root never touch them; `cd` into each one for its own `git add`/`commit`/`push`.

## 5. Sanity-check Milestone 1 actually runs, before building anything new

```powershell
cd 01-knowledge-agent\src\KnowledgeAgent.Api
dotnet restore
dotnet run
```

Hit the chat endpoint once (curl, or the Swagger/OpenAPI page `dotnet run` prints a URL for) with a trivial prompt and confirm you get a real Claude response back, not an auth error. If it fails, check the user-secrets key is actually set (`dotnet user-secrets list`) before assuming the code is broken.

### Optional: Milestone 8 needs no key at all

If you want a quick win before dealing with API keys, `03-demand-forecast` is fully self-contained — no account, no key, just `dotnet run`. `dotnet test` from its `tests/DemandForecast.Tests` folder runs 4 tests in a few seconds and should all pass with no setup.

## 6. You're ready for Milestone 2 onward

At this point: tools installed, API keys stored via user-secrets (never in a file), repos cloned, Milestone 1 confirmed working end-to-end against the real API. Check `01-knowledge-agent/README.md`'s status section for which milestones already made it into the clone, and `ROADMAP.md`'s milestone table for what's next.

## If something's blocked

Same rule as every other project in this portfolio: if something is blocked and you can't fix it in a few minutes, flag it clearly rather than quietly substituting something weaker (a different provider, a hardcoded key, skipping the eval step). That's worth a fresh conversation, not a silent workaround.
