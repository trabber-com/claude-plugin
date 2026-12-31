# Trabber

Search and compare travel prices from a conversation with Claude: flights, multi-city flights, hotels and
other accommodation, rental cars and trains.

[Trabber](https://www.trabber.com) is an independent travel metasearch engine. It searches the websites of
airlines, travel agencies and booking sites at the moment you ask, compares their prices and gives you a
direct link to book with the seller you choose. Trabber does not sell travel itself.

## What you can ask

- "Find return flights from Madrid to Rome for two adults from the 18th to the 21st of next month."
- "I can travel any weekend next month. Where can I fly from Barcelona for under 120 euros?"
- "Find a well-rated four-star hotel in Lisbon from the 10th to the 13th of next month."
- "Compare automatic rental cars at Palma de Mallorca airport for the first week of July."
- "Find direct trains from Madrid to Barcelona next Friday morning."
- "Show me the direct ones only", "sort them by duration", "which ones include breakfast?"

A live search takes between 30 and 90 seconds. Sorting, filtering and paging through its results is
instant and does not launch a new search. For now, trains can only be searched in Spain.

## What is in the plugin

- **The Trabber connector**, the remote MCP server at `https://www.trabber.com/mcp`, with the tools that
  launch searches and read, filter and sort their results.
- **The skill `compare-travel-prices-with-trabber`**, which tells Claude which tool fits each request, how
  to refine a search without launching it again and how to present prices and booking links.

The plugin runs nothing on your computer: it has no scripts, hooks or local servers.

## Connecting your account

The connector asks you to sign in to your Trabber account, or to create one for free, the first time you
use it. Your account sets the market, currency and language of your searches and keeps your search
history, which you can also see on trabber.com.

## Data

Claude sends Trabber the details of each search you ask for: places, dates, number of travellers and ages
of the children, rooms, and the filters you apply. Trabber stores those searches in your account, as it
does when you search on its website, and sends the search criteria to the travel websites it compares in
order to get their prices. It receives nothing else from your conversation. Bookings and payments happen
on the seller's website, never in Claude or in Trabber.

- Help and troubleshooting: https://www.trabber.com/ai-plugin/
- Privacy policy: https://www.trabber.com/show/legal#privacy
- Terms: https://www.trabber.com/show/legal#terms
- Support: https://www.trabber.com/contact
