# Watcher — Rainmeter Market Regime Monitor

**Watcher** is a Rainmeter desktop skin that monitors market regime behavior, visualizes capital flows across five major market dimensions, and displays a model ETF portfolio based on prevailing market conditions.

Watcher provides a compact, continuously updated view of market conditions, helping users understand not only what the market is doing, but also the broader forces influencing its behavior.

**What makes this skin different**
Watcher is not another stock market ticker or price-monitoring skin. While traditional market skins tell you what the market is doing, Watcher is designed to help you understand why it is doing it. It monitors five underlying market regime flows—risk appetite, inflation, dollar strength, liquidity, and credit conditions—and translates them into continuous visual indicators that reveal where capital is moving and what forces are shaping the market environment. It combines these regime signals with S&P 500 performance and contextual market commentary, then takes the analysis a step further by presenting a model ETF portfolio with asset categories and suggested allocation percentages. Rather than simply watching prices move, Watcher provides a broader framework for interpreting market conditions, understanding the forces behind those movements, and seeing how a portfolio might be positioned in response. It is a market intelligence dashboard, not just a market data display.

You can build off this skin, but keep in mind my endpoints give proprietary data such as the continuous regime scores and model portfolio output.

### Features
**Market Regime Monitoring**

![Watcher](ScreenShot.png)

Watcher tracks five market regime dimensions and displays a continuous score for each:

|Regime	|Lower / Left Side|	Upper / Right Side|
|--|--|--|
|Risk	|Risk Off	|Risk On|
|Inflation	|Inflation	|Deflation|
|Dollar	Weak |Dollar	|Strong Dollar|
|Liquidity	|Contracting	|Expanding|
|Credit / Funding	|Tight	|Liquid|

Each regime is represented by a horizontal indicator with a movable pointer showing its current position.

The scores provide a visual representation of the prevailing market environment and the direction of capital flows.

### S&P 500 Market Overview

Watcher displays market data for the S&P 500 (^GSPC), which serves as a proxy for broader equity market behavior.

Displayed information includes:

- Current index value.
- Market movement and percentage change.
- A timestamp indicating the latest data update.
- A textual market summary explaining the factors influencing current market behavior.

The market summary provides additional context to help interpret the regime indicators.

### Model ETF Portfolio

Watcher displays a model portfolio of ETF selections organized into asset classes and allocation percentages.

The portfolio grid includes:

|Field	|Description|
|--|--|
|Symbol	|ETF ticker symbol|
|Asset Class / Bucket	|Asset category or investment theme|
|Allocation	|Percentage of the model portfolio|

Up to eight ETF selections can be displayed. The model allocator will only output up to 8 ETFs. This is a design feature.

**Interactive ETF links:** Clicking an ETF symbol opens its historical price chart in a web browser, using Stock Analysis with a three-month chart period.

**Automatic Updates**

Watcher refreshes its data automatically.

- Rainmeter skin update interval: 60 seconds.
- WebParser data refresh interval: 60 seconds.
- Data is retrieved from a configurable HTTP endpoint.

### Architecture

Watcher uses Rainmeter's WebParser plugin to retrieve and parse tab-delimited market data from a server endpoint.

The server provides the market regime scores, ETF portfolio selections, S&P 500 information, and market commentary.

The Rainmeter skin is responsible for displaying the returned information through text meters, graphical indicators, and interactive elements.

### Data Endpoint

The default configuration uses a locally hosted endpoint:

```ini
TargetURL=http://localhost:5004/getmeter/csv
```

Alternative endpoints are included as commented configuration options.

```ini
TargetURL=http://meter.jgilmore.com/getmeter/csv
```

The endpoint must be accessible from the machine running Rainmeter and return data in the format expected by the WebParser regular expression.

### Installation
1. Install Rainmeter if it is not already installed.
2. Clone or download this repository.
3. Place the Watcher skin files in your Rainmeter Skins directory.
4. Configure the TargetURL variable to point to your data endpoint.
5. Ensure the endpoint is running and returning correctly formatted data.
6. Open Rainmeter's Manage window.
7. Locate and load the Watcher skin.

### Required Assets

The skin references the following image assets:

- Background.png — Skin background.
- GraphBar.png — Horizontal regime indicator background.
- Pointer.png — Position indicator for regime scores.

Ensure these assets are available in the appropriate skin directory.

### Configuration

The primary configuration options are located in the [Variables] section.

Variable	Description
fontName	Display font
textSize	Default text size
colorBar	Regime graph color
colorText	Text color
barLeft	Horizontal graph starting position
legendRight	Right-side legend position
TargetURL	Market data endpoint

The skin also includes several predefined colors that can be used to customize the display.

### Data Format

The endpoint returns a tab-delimited record containing 39 fields.

The expected field layout is:

|Field(s)	|Content|
|--|--|
|1	|Timestamp|
|2–11	|Market regime scores and associated values|
|12–35	|Eight ETF selections, asset buckets, and allocations|
|36–38	|S&P 500 market information|
|39	|Market commentary|

The WebParser measure uses a regular expression to capture the individual fields. Each subsequent measure extracts its corresponding value using StringIndex.

Important: The server response must maintain the expected field order and tab-delimited format.

### Requirements
- Windows
- Rainmeter
- Rainmeter WebParser plugin
- A running Watcher-compatible data endpoint
- Internet access for external ETF charts and market links

### Disclaimer

Watcher is an informational market-monitoring and visualization tool.

The displayed regime scores, market commentary, and ETF allocations are model-generated or model-provided information. They are not guarantees of future market performance.

The model portfolio is presented for informational and educational purposes only. It does not constitute investment advice, a recommendation to buy or sell securities, or a personalized investment strategy.

Users are responsible for conducting their own research and evaluating the suitability of any investment decisions.

The S&P 500 is used as a proxy for general market behavior and does not represent the entire investment universe.

### License

Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported (CC BY-NC-SA 3.0).

You are free to share and adapt this project under the following conditions:

Attribution: Give appropriate credit to the original author.
NonCommercial: Do not use the material for commercial purposes.
ShareAlike: Distribute adaptations under the same license.

See the Creative Commons BY-NC-SA 3.0 license for details.

### Author

Jerry
Gilmore Software
https://gilmoresoftware.com