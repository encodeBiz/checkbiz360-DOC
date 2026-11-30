# Your operations manager in Claude or ChatGPT

Building the week, adding the new hires, finding out who has not clocked in this morning and who can cover for them: it is the work that eats the evenings of whoever runs the operation. If you already use Claude or ChatGPT, you can hand it over. Connect CheckBiz360 to your assistant and ask for things in your own words: it does them in CheckBiz360 with your permissions, shows you what it is about to do, and saves nothing until you say yes.

---

## What it solves

- **"How is today going?"** Who has clocked in, who has not, who was late and which tasks have not started on time, site by site, starting with what needs attention.
- **"Lucía hasn't clocked in. Who can cover her ten o'clock job?"** The assistant tells you who is free at that time, who could with caveats and who is not available, and makes the change once you choose.
- **"Build next week for the North crew like last week, but Marta is off on Thursday."** It prepares the whole week, shows it to you and applies it when you confirm.
- **"Add these twelve people and these three sites."** Paste the list your accountant sent, an Excel file or a photo: the assistant reads it, tells you what it will create, and creates it.
- **"What is going on this month?"** It gives you the month's analysis: which site needs attention and why, who sustains the operation, where clocking in fails and what to fix first. It compares weeks, costs and alerts, and produces the working-time report you need.
- **"Which customer leaves me the least margin?"** It shows you the portfolio with what each contract brings in and what it costs, and adds the new customer, their address and their contract when you dictate them.

It does all this with the permissions of whoever connects: no more and no less than that person can do in the panel.

---

## How it works, in three steps

| Step | What happens |
|---|---|
| **1. Connect** | Just once, with one address that works for all your companies. It takes two minutes. |
| **2. Ask** | In Claude or ChatGPT, in your words: "how is today going?", "build", "change", "add", "who…?". |
| **3. Review and confirm** | The assistant shows what it is about to do. It only applies it when you say yes. |

---

## 1. Connect

The connection address is in the panel under **Tools** (in the menu, for owners and administrators), with a button to copy it. It is the same for every company you administer and it is not published outside the panel: copy it from there.

**In Claude**

1. Open **Settings → Connectors** and click **Add custom connector**.
2. Type a name (for example, *CheckBiz360*), paste the address and click **Add**.
3. Click **Connect**, sign in with your CheckBiz360 user and your verification code, and authorise access.

**In ChatGPT**

1. Open **Settings → Apps & Connectors** and click **Create**. If it is not there, first enable developer mode under **Advanced settings**.
2. Type a name, paste the address as the server URL, choose **OAuth** authentication and confirm.
3. Sign in with your CheckBiz360 user and your verification code, and authorise access.

When you authorise, you will see the list of companies it will have access to: the ones you administer. If you are given access to another company later, the assistant sees it without reconnecting; if your access is removed, it stops seeing it.

> **If you connected a company earlier with its own address**, it keeps working for that company. To work with all of them from a single connector, add the address you will find under **Tools**.

> **Before you start:** you need two-factor authentication enabled and to be an owner or administrator of at least one company. If the connection will not let you in, it is almost always one of those two.

---

## 2. Which company it works with

If you administer more than one company, the assistant asks at the start which one you want to work with. From then on:

- **It always names the company** when it proposes a change, so there is no doubt.
- **It does not mix companies** in a single action.
- **To switch**, just say so: "now for South Cleaning". You can have two conversations open with different companies without them getting in each other's way.

---

## 3. What you can ask

There are no commands to learn. Tell it what you need as you would tell someone on your team.

### See how the day is going

Who is working, who is on a break, who has not clocked in, who was late and by how much, working days left unclosed or still open since yesterday, clock-ins waiting for validation, and tasks due today or not started on time. It is the same data as the panel's home page. If you ask "what should I look at first?", it starts with the alerts.

The assistant says what it sees, not what it assumes: "has not clocked in", never "did not come in". CheckBiz360 knows the first; only you know the second.

### Cover for someone

Ask it who can cover a task. It answers in three groups:

- **Free:** their schedule covers that slot and they have nothing else at that time.
- **With caveats:** their shift does not cover the whole slot, or they already have another task at that time; it tells you which.
- **Not available:** on holiday, on leave, on a public holiday or without a shift that day, with the reason.

If the task is today, it also tells you who has clocked in. You choose the person; the assistant makes the change with the before and after in front of you.

### See availability

How many people are available each day at each site, and who is missing on a given day and why. It lets you spot next week's thin day before it arrives. In very large companies the query goes site by site.

### Build the whole week

- **Copy last week**, with the changes you tell it.
- **From scratch**, dictating the jobs.
- **From a document**: the rota your management software prints, an Excel file, a photo of the paper. The assistant reads it, recognises your people and turns it into each person's week.

What gets loaded for each person is decided by their [schedule mode](../04-calendar-and-schedules/114-shift-calendar-by-date.md#the-three-schedule-modes), as in the [roster importer](../04-calendar-and-schedules/108-import-the-weekly-schedule.md):

- For someone **By shifts**, their shifts for the week, without creating or touching any task.
- For someone **By tasks**, their jobs as tasks, which replace their week. Jobs the person had already started are kept.
- For someone on **Standard week**, nothing is uploaded: the assistant tells you, and to load their week you first have to change their mode.

In all three cases it shows you the proposal person by person, with the warnings worth checking (two jobs that overlap, a day that is a public holiday for someone), and a link to an Excel file with everything so you can review it calmly. Each person included in the proposal goes with their whole week: days without shifts are off, and anyone not in the proposal is not touched. Each person receives their week on their phone only when you confirm.

There is no limit: if the rota is very large, the assistant loads it in parts and you confirm once at the end. If the week changes, ask it to propose it again with the right version: what was already there is replaced and nothing is duplicated.

### Load shifts on specific days

For anyone who is [By shifts](../04-calendar-and-schedules/114-shift-calendar-by-date.md), the assistant loads the shifts on the days you tell it, for one week or several, without creating, moving or deleting any task: "Marta and Luis, 7 to 15 Monday to Thursday next week; Friday off". Each day you send replaces whatever that day had; the others stay as they were. It shows you each day with what was there and what will be left, plus any public holidays or absences that fall in between, and writes when you confirm. It does not load past days.

If someone is on **Standard week**, it does not load shifts for them: it suggests switching them to **By shifts** first. If they are **By tasks**, it only switches them to **By shifts** if you expressly ask; their tasks stay, and it warns you about any that would fall outside the shifts.

### See the week of any date

Ask for the week of a person or a branch, for any date you like. It shows it according to each person's mode: their standard week, their loaded shifts (marking the days not loaded, which are off) or their tasks, with public holidays and absences.

### Single changes

Create a task, move it to another day or time, hand it to someone else, cancel it. Also change the standard week of someone on **Standard week**, or change the schedule mode: **Standard week** or **By shifts** for a person or a whole branch, and **By tasks** for a person. If someone has tasks that do not fit **By tasks** (no start time, spanning several days or overlapping), it does not change it and tells you how many. Before touching anything it shows you the before and after and waits for your yes.

### Which job and which supplements each person goes with

If someone has [several jobs](../02-employees/140-several-jobs-for-the-same-person.md) or the work carries a [supplement](../02-employees/141-supplements.md) (driving, public holiday, night work), say so when you ask for the task or the shift, by name: "put Luis on Saturday from 22 to 6 as a driver and with night work". For someone already on a task they are changed the same way: "for Marta, on tomorrow's task, remove the public holiday supplement" or "have her go as supervisor". If you say nothing, the person goes with their default job and without supplements: the assistant does not add them on its own. The names have to be the ones in your catalogue; if it does not recognise one, it tells you.

### Public holidays and absences

See, create, change or delete the public holidays of the company or of a branch, and a person's holidays, sick leave and permitted leave. Before creating anything it asks you whether it is paid: it does not assume.

### Incidents and expenses

Which [incidents](../06-tasks/125-task-incident.md) are open, and resolving them: marking it as solved, replanning the task (another day, another person) or cancelling it. Also the expenses the staff have logged and are pending: it approves or rejects them, and a rejection always carries the reason, which the person reads in the app.

### Keep the customer portfolio

- **See:** the customers, their contracts and the profitability of each one: what it brings in, what it costs in hours and expenses, and whether it goes over the planned hours. The assistant tells you what it implies, not just the figure.
- **Maintain:** add a customer and change their details, add, change or remove their addresses, create a contract, change it, close it or reopen it, and log an external expense against a contract. When adding a customer it asks you which branches they will be at, or whether at all of them.
- **In tasks:** when creating a task for a customer it asks you whether people clock in at the customer's address or at the branch and, if the customer has several contracts in force, which one it falls under.

Nothing in the portfolio is deleted from the assistant: the customer is archived and the contract is closed. The contract PDF and the receipts are uploaded and viewed in the panel. The customer's tax ID does not go through the assistant either: it is completed in their record, in the panel. See [Customer portfolio](../17-customer-portfolio/117-what-is-the-customer-portfolio.md).

### Check the inventory

If your company has the inventory, you can ask it what stock there is, which orders are in progress and what material is out of the warehouse. Moving material (transfers, handovers, receipts and recounts) is done in the panel or in the app.

### Add people and sites

A single person or site, or many at once from your accountant's list, an Excel file or a document. The assistant checks who already exists, tells you what it will create and which address it understood for each site, and creates everything when you confirm. The app welcome is not sent automatically: ask for it once you have checked everything is right. The ID document (DNI/NIE) does not go through the assistant: complete it in each person's record, in the panel.

### Analyse

- **Week-by-week trends:** clock-in coverage, lateness, tasks on time, hours and cost, for the whole company or by site.
- **This month's costs** against last month. If someone has no rate, the amount comes out as partial and the assistant tells you.
- **The alerts** the panel considers important, ordered by severity.
- **The month's analysis**, the same as the panel's Analysis tab: reliability, site effect and dependency; which branches need attention and why; planned, worked and unrecorded hours; who has the most experience and who can cover another role; location and clock-in failures; and the cross-check of all of it per person. The assistant does not recite it: it tells you what one finding implies about another and what to do first. A finding shared by almost the whole workforce is about the operation, not the people, and configuration problems (a fence that is too narrow, someone the system will not let clock in) are reported without naming anyone.
- **A person's or a site's profile:** their behaviour pattern (regular and punctual, specialist, free-spirited, needs attention…) and the evaluated indicators, each with its reading, its consequence and the action the platform suggests. It needs a pattern with at least twenty working days.
- **The trajectory:** how a person or a site has drifted over recent days, with the key changes and profile changes dated. A dated profile change is the best clue for asking what happened that day.
- **Headcount over time:** active, inactive and dismissed at the close of each month, with hires and exits.
- **Any statistic from the panel, for a date range:** cost and hours by site, cost per hour, punctuality and minutes late, overtime and deficit hours, activity, suspicious or failed clock-ins, start and end times, distance to the site and geographic compliance, cost against budget, weekly trends, site ranking, hourly distribution, productivity per person and salary estimate. The same figures as the Statistics tab: if the figure is there, you can ask for it here.
- **The consolidated data of a person or a site:** their real average start and end times and how much they vary, their weekly load day by day, their cost per hour and per working day with its efficiency and variability, and how many valid working days support the pattern.
- **The working-time report** as PDF or Excel, for the company, a site or a person, between the dates you say. It gives you a link that expires in one hour, and the report also stays in the panel's report history.

---

## 4. What protects you

- **Nothing is saved without your yes.** Anything that changes the operation is proposed first and applied when you confirm. If you close the conversation without confirming, nothing happens.
- **It acts with your permissions, checked on every request.** It cannot do anything you could not do in the panel.
- **Whoever stops administering stops getting in, immediately.** If you remove or deactivate a collaborator in the company, their assistant loses access to it at that very moment. If they no longer administer any company, their connection is cut entirely.
- **You see who has an assistant connected, and you disconnect it.** Under **Tools**, the **Assistants connected to this company** block lists every assistant that reaches your company: whose it is, whether it is Claude or ChatGPT, and when it was last used. With **Disconnect**, it loses access immediately. In the company settings, the **Collaborators** tab also shows each person's assistants under their name. To use it again, that person will have to connect it again with their user and verification code.
- **It does not guess who you mean.** If a name is unclear or two people look alike, it asks, showing each person's email.
- **Times are the site's times.** "At ten" means ten in the branch's time zone, even if you are somewhere else.

---

## Privacy

When you connect, your employees' names and operational data are sent to the Claude or ChatGPT account you use. It is best to use a company account, not a personal one, and to check what that service does with your data. You can remove the connector at any time from Claude or ChatGPT, or disconnect it under **Tools**: from that moment the assistant no longer has access.

---

## Common problems

| What happens | What to do |
|---|---|
| **Create** does not appear in ChatGPT | Enable developer mode under **Advanced settings** and go back to **Apps & Connectors**. |
| The connection will not let me in | Check that two-factor authentication is enabled and that you are an owner or administrator of a company. |
| It says it has no access to a company | You do not administer it, or your access was removed. Ask it to show your companies: they are the ones you administer today. |
| I am not sure which company it is working with | Ask it. Tell it the company if you want to switch. |
| It says it cannot find a person | Their record may use a different name. Give it that person's email. |
| It proposes but does not apply | Say it clearly: "confirm", "apply it". It makes no changes without an explicit yes. |
| It suddenly stopped working | Reconnect from Claude or ChatGPT. It happens if someone disconnected it under **Tools** or your access to your companies was removed. |

---

## Who can connect

Owners and administrators with two-factor authentication enabled. Each person only sees the companies they administer.

---

## Related articles

| Article | Description |
|---|---|
| [The home page: today, alerts and recent weeks](../07-operational-intelligence/112-the-home-page-today-alerts-and-recent-weeks.md) | The same data the assistant tells you, in the panel |
| [Availability board](../04-calendar-and-schedules/98-availability-board.md) | The availability the assistant cross-checks to cover for someone |
| [Import the weekly schedule](../04-calendar-and-schedules/108-import-the-weekly-schedule.md) | The same thing you ask the assistant for, done with an Excel sheet from the panel |
| [Add branches and staff from Excel](../02-employees/110-add-branches-and-staff-from-excel.md) | Bulk onboarding from the panel |
| [Organisation configuration](../08-branches-and-organisation/61-organisation-settings.md) | Where the Collaborators tab is |
| [Two-factor authentication](../02-employees/09-two-factor-authentication.md) | The second factor the connection requires |
| [Several jobs for the same person](../02-employees/140-several-jobs-for-the-same-person.md) | The jobs you can name to the assistant |
| [Supplements](../02-employees/141-supplements.md) | Your company's supplement catalogue |
| [Customer portfolio](../17-customer-portfolio/117-what-is-the-customer-portfolio.md) | Customers, contracts and profitability, in the panel |
