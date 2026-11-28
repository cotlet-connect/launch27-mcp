# Launch27 API integration and MCP server: connect Launch27 to ChatGPT, Claude and any AI agent

**Launch27 API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Launch27 account.** Launch27 has no official MCP server and no ChatGPT or Claude app; it has a REST API, but its public documentation page returns an error today and keys are not described for owners (checked 27 Nov 2026). Cotlet.dev connects your own signed-in Launch27 account to any AI agent, so you ask in plain words and the AI helps you assign new bookings to teams, find unpaid bookings, turn one-time cleans into recurring and add up team pay.

## What you can ask

> List this week's new bookings with no team assigned, and suggest a team for each from the regions and availability set in Launch27. Assign only after I say yes.

> List bookings changed, rescheduled or cancelled in the last 48 hours with the customer and team, so I can warn the teams.

> Every morning, list yesterday's new bookings with date, address, frequency and price, and the total value.

> Which one-time customers had a cleaning in the last 30 days and have no recurring booking? Draft an offer for each.

> List completed bookings with no payment or a failed Stripe charge, with the customer and amount.

## What owners and office staff of house cleaning companies ask their AI to do in Launch27

From owners and office staff of house cleaning companies' posts on Reddit, forums, review sites and the Launch27 help center (checked 27 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Assign new bookings to teams | "List this week's new bookings with no team assigned, and suggest a team for each from the regions and availability set in Launch27. Assign only after I say yes." | When you ask |
| Reschedules and change requests in one list | "List bookings changed, rescheduled or cancelled in the last 48 hours with the customer and team, so I can warn the teams." | Daily |
| Daily summary of new bookings | "Every morning, list yesterday's new bookings with date, address, frequency and price, and the total value." | Daily |
| Turn one-time cleans into recurring | "Which one-time customers had a cleaning in the last 30 days and have no recurring booking? Draft an offer for each." | Weekly |
| Unpaid and failed payments | "List completed bookings with no payment or a failed Stripe charge, with the customer and amount." | Your own endpoint, called from a sheet or n8n |
| Cleaner pay per period | "Calculate each team's pay for the last pay period from completed bookings and show the totals to export." | Your own endpoint, called from a sheet or n8n |
| Referral and promo codes check | "List promo and referral codes used this month, how many bookings each brought and what discount it cost." | When you ask |
| Customer list to a CRM or sheet | "Export all customers with at least one booking this year into a sheet with email, phone, frequency and last booking date." | Your own endpoint, called from a sheet or n8n |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Launch27 API

Launch27 has a REST API for booking forms and the customer portal, but the documentation page linked from its site returns 404 and the help center does not say which plan includes it or how an owner gets a key (checked 27 Nov 2026). With Cotlet.dev you build your own Launch27 API: show your AI agent a job once in your signed-in Launch27 account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/launch27

Endpoints you can build in a few minutes (none of them exists until you build it):

- `unassigned-bookings`: Upcoming bookings without a team, with date, address and region
- `unpaid-bookings`: Completed bookings with no payment or a failed charge
- `team-pay`: Pay per team for a period from completed bookings
- `new-bookings`: Yesterday's new bookings with date, address, frequency and price
- `active-customers`: Customers with a booking this year, with email, phone and last booking date
- `assign-team`: Put a team on a booking after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/unassigned-bookings`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Launch27 tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"launch27":{"command":"uvx","args":["launch27-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t launch27-mcp .
docker run -i --rm -e COTLET_API_KEY launch27-mcp
```

Tools: `launch27_guide`, `launch27_status`, `launch27_open`, `launch27_read`, `launch27_click`, `launch27_type`, `launch27_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install launch27-mcp        # or run it once: uvx launch27-mcp connect
launch27-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 launch27_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 launch27_agent.py status    # is Launch27 ready in your Cotlet.dev account
python3 launch27_agent.py guide     # Launch27 screens and sign-in link
python3 launch27_agent.py read      # open Launch27, read the page, close the browser
python3 launch27_agent.py tools     # list Cotlet.dev tools
python3 launch27_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Launch27

These are real jobs Launch27 users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Launch27 account.

### Bookings and teams

#### Can ChatGPT or Claude handle assigning new bookings to teams in Launch27 for me?

Yes. With Cotlet, your agent lists this week's new bookings in your Launch27 account with no team assigned and suggests a team for each from the regions and availability you set. Nothing is assigned until you say yes.

Ask your agent: "List this week's new Launch27 bookings with no team assigned, and suggest a team for each from the regions and availability set. Assign only after I say yes."

As an API endpoint: Yes. Save the unassigned-bookings check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can ChatGPT or Claude handle reschedules and change requests in one list in Launch27 for me?

Yes. Launch27's Zapier app has booking triggers only, no actions. With Cotlet, your agent reads the Bookings activity in your account and lists what changed, was rescheduled or cancelled in the last 48 hours, with the customer and team, so you can warn the teams.

Ask your agent: "List Launch27 bookings changed, rescheduled or cancelled in the last 48 hours with the customer and team, so I can warn the teams."

As an API endpoint: Yes. Save the change list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to message the teams.

#### Can ChatGPT or Claude handle a daily summary of new bookings in Launch27 for me?

Yes. Launch27's Zapier app can trigger on bookings but has no actions. With Cotlet, your agent reads yesterday's new bookings in your account and lists date, address, frequency and price with the total value.

Ask your agent: "List yesterday's new Launch27 bookings with date, address, frequency and price, and the total value."

As an API endpoint: Yes. Save the summary as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to send it to email or Slack.

### Customers and recurring cleans

#### Can ChatGPT or Claude handle turning one-time cleans into recurring ones in Launch27 for me?

Yes. With Cotlet, your agent reads the Customers and Bookings in your Launch27 account, finds one-time customers cleaned in the last 30 days with no recurring booking and drafts an offer for each. Nothing is sent until you say yes.

Ask your agent: "Find Launch27 one-time customers cleaned in the last 30 days with no recurring booking and draft a recurring-clean offer for each."

As an API endpoint: Yes. Save the customer list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### Can ChatGPT or Claude handle moving my customer list from Launch27 to a CRM or sheet?

Yes. Launch27 exports customers to CSV and its Zapier app has a new-customer trigger. With Cotlet, your agent narrows the list to customers with a booking this year and adds email, phone, frequency and last booking date to your sheet or CRM. Nothing is added until you say yes.

Ask your agent: "Put all Launch27 customers with a booking this year into my Google Sheet with email, phone, frequency and last booking date."

As an API endpoint: Yes. Save the customer read as an endpoint in Cotlet that returns the rows as JSON, and call it monthly from n8n or Make to update your CRM.

### Payments and team pay

#### Can ChatGPT or Claude handle unpaid and failed payments in Launch27 for me?

Yes. With Cotlet, your agent reads the Payments in your Launch27 account and lists completed bookings with no payment or a failed Stripe charge, with the customer and the amount. It only reads, so nothing changes in Launch27 or Stripe.

Ask your agent: "List completed Launch27 bookings with no payment or a failed Stripe charge, with the customer and amount."

As an API endpoint: Yes. Save the unpaid list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to post it to Slack.

#### Can ChatGPT or Claude handle cleaner pay per period in Launch27 for me?

Yes. Launch27 exports team payments to CSV from Pay Teams. With Cotlet, your agent works out each team's pay for the last period from completed bookings and shows the totals as a table you can export. It only reads.

Ask your agent: "Calculate each Launch27 team's pay for the last pay period from completed bookings and show the totals in a table I can export."

As an API endpoint: Yes. Save the pay calculation as an endpoint in Cotlet and call it at the end of each pay period from n8n, Make or a script.

#### Can ChatGPT or Claude handle checking referral and promo codes in Launch27 for me?

Yes. With Cotlet, your agent reads the Promotions and Bookings in your Launch27 account and lists the promo and referral codes used this month, how many bookings each brought and what discount it cost. It only reads.

Ask your agent: "List Launch27 promo and referral codes used this month, how many bookings each brought and what discount it cost."

As an API endpoint: Yes. Save the code report as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

## Questions from Launch27 users

**Does Launch27 have an API?**

Launch27 has a REST API for booking forms and the customer portal, but the documentation page linked from its site returns 404 and the help center does not say which plan includes it or how an owner gets a key (checked 27 Nov 2026). With Cotlet.dev you build your own Launch27 API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/launch27

**How do I connect Launch27 to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Launch27 once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Launch27 API key.

**Is there a way to use Claude with Launch27?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Launch27 account.

**Is there a Launch27 MCP server?**

Launch27 has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Launch27 account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Launch27 have an API or MCP server I can use for my cleaning business?**

Launch27 has no official MCP server. It has a REST API for booking forms, but its public documentation page returns an error today and keys are not described for owners (checked 27 Nov 2026). Cotlet.dev works in your Launch27 admin account in a browser.

**Is Launch27 the same as Automaid?**

They appear to be the same software under two names. Cotlet.dev works in the admin panel either way.

## Find it on

- [Launch27 on Cotlet.dev](https://cotlet.dev/integrations/mcp/launch27?utm_source=github&utm_medium=readme&utm_campaign=launch27&utm_content=find)
- [PyPI package launch27-mcp](https://pypi.org/project/launch27-mcp/)
- [Odel](https://odel.app/modules/cotlet/launch27)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/launch27/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/launch27?utm_source=github&utm_medium=readme&utm_campaign=launch27

Start free: https://cotlet.dev/signup?app=launch27&utm_source=github&utm_medium=readme&utm_campaign=launch27
