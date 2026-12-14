# Awesome FININT [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of amazingly awesome FININT tools and resources.
[Financial intelligence (FININT)](https://en.wikipedia.org/wiki/Financial_intelligence) is the gathering of information about the financial affairs of entities of interest, to understand their nature and capabilities, and predict their intentions. Generally the term applies in the context of law enforcement and related activities.

This list is to help all of those who are into Cyber Threat Intelligence (CTI), threat hunting, or OSINT. From beginners to advanced. 

**Happy data crunching.**

*May your queries be fast and your leads be solvent.*

**Keep digging, stay liquid.**

## 📖 Table of Contents

 - [Corporate and Ownership Intelligence](#-corporate-and-ownership-intelligence)
   - [Company Research and Registries](#-company-research-and-registries)
   - [Beneficial Ownership](#-beneficial-ownership)
   - [Job Search Resources](#-job-search-resources)

 - [KYC PEP and Asset Tracing](#-kyc-pep-and-asset-tracing)
   - [People Investigations](#-people-investigations)
   - [PEP and Sanction Checklists](#-pep-and-sanction-checklists) 
   - [Vehicle and Automobile Research](#-vehicle-and-automobile-research) 
   - [Maritime and Shipping Finance](#-maritime-and-shipping-finance) 
   - [Aviation Tracking](#-aviation-tracking) 

 - [Markets and Economic Data](#-markets-and-economic-data)
   - [Economic Data and Statistics](#-economic-data-and-statistics)
   - [Central Banking and Monetary Authorities](#-central-banking-and-monetary-authorities)
   - [Stock Markets and Commodities](#-stock-markets-and-commodities) 
   - [Cryptocurrency and Blockchain](#-cryptocurrency-and-blockchain) 

 - [Financial Crime and Threat Intel](#-financial-crime-and-threat-intel)
   - [Data Breach and Leak Search](#-data-breach-and-leak-search) 
   - [Dark Web Search Engines](#-dark-web-search-engines) 
   - [Financial Threat Intelligence](#-financial-threat-intelligence) 
   - [Money Laundering and AML Resources](#-money-laundering-and-aml-resources) 

 - [Data Mining and Analysis Tools](#-data-mining-and-analysis-tools)
   - [Financial Data Visualization](#-financial-data-visualization)
   - [Code and File Search](#-code-and-file-search)
   - [Document and Slides Search](#-document-and-slides-search)
   - [Web History and Capture](#-web-history-and-capture)

 - [Learning and Community](#-learning-and-community)
   - [Academic Resources and Grey Literature](#-academic-resources-and-grey-literature)
   - [FININT Blogs and News](#-finint-blogs-and-news)
   - [Other Resources](#-other-resources)
   - [Related Awesome Lists](#-related-awesome-lists)
 
## [↑](#-table-of-contents) Contributing

Please read [CONTRIBUTING](./CONTRIBUTING.md) if you wish to add tools or resources. Feel free to help 🥰 us grow this list with great resources.

## [↑](#-table-of-contents) Credits and Acknowledgments

This project is a specialized deep dive into Financial Intelligence, building upon the foundations of general OSINT research.

**Source Material:**
* Portions of this list were inspired by and adapted from the [i-intelligence's OSINT Tools and Resources Handbook](http://www.i-intelligence.eu/open-source-intelligence-tools-and-resources-handbook/).

**Global OSINT Inspiration:**
* Special thanks to [jivoi](https://github.com/jivoi) and [spmedia](https://github.com/spmedia) for their extensive work on the [Awesome OSINT](https://github.com/jivoi/awesome-osint) list, which served as a structural reference and starting point for this financial-focused extension.

## [↑](#-table-of-contents) Corporate and Ownership Intelligence

### [↑](#-table-of-contents) Company Research and Registries

*Corporate registries are the primary source for verifying a legal entity's existence, its registered office, current status, and official representatives. This data forms the baseline for identifying shell companies and mapping inter-corporate networks.*

  * **Official Registries & Networks**

      * [OpenCorporates](https://opencorporates.com/registers): The largest open database of companies in the world, linking millions of records to official sources and tracking corporate histories.
      * [European e-Justice Portal (BRIS)](https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en): A central search point for business registers across the EU, providing real-time data on over 20 million European companies.
      * [Corporate Registry Directory](https://www.corpsearch.net/): A comprehensive directory providing direct access to over 120 domestic and international business registries.

  * **Specialized Identifiers & Reporting**

      * [Research Organization Registry (ROR)](https://ror.org/): A community-led registry of persistent identifiers for research organizations, essential for disambiguating entities in grants and institutional funding research.
      * [Corporate Register](https://www.corporateregister.com/): The world's largest directory of corporate non-financial reports (ESG and CSR). Analysts use this to audit a company’s public commitments versus its actual financial flows.

### [↑](#-table-of-contents) Beneficial Ownership

*The "Ultimate Beneficial Owner" (UBO) is the natural person who ultimately exercises control over a legal entity. Identifying UBOs is critical for uncovering money laundering schemes, detecting sanctions evasion, and performing deep due diligence.*

  * **Global Aggregators**

      * [OpenOwnership Register](https://register.openownership.org/): A global database linking millions of beneficial ownership records across multiple jurisdictions using a standardized data model (BODS).
      * [OpenScreening](https://resources.linkurious.com/openscreening): A powerful collaboration between OpenOwnership and OpenSanctions that allows you to visualize links between beneficial owners and sanctioned individuals or PEPs.
      * [ICIJ Offshore Leaks Database](https://offshoreleaks.icij.org/): The definitive source for data from the Panama Papers, Pandora Papers, and other major offshore leaks, revealing secret owners of trusts and shell companies.

  * **Identification & Verification**

      * [Global LEI Index (GLEIF)](https://www.gleif.org/en/lei-data/global-lei-index): Provides the Legal Entity Identifier (LEI) for companies worldwide. It answers "who owns whom" by mapping direct and ultimate parent companies for entities engaged in financial transactions.
      * [OCCRP Aleph](https://aleph.occrp.org/): A data investigative tool by the Organized Crime and Corruption Reporting Project. It indexes millions of records, including corporate filings and leaked databases, to trace ownership chains.

  * **Methodology & Standards**

      * [Open Ownership Data Standard (BODS)](https://www.openownership.org/en/topics/beneficial-ownership-data-standard/): Technical documentation on how beneficial ownership data is structured, useful for developers building FININT data pipelines.

### [↑](#-table-of-contents) Job Search Resources

*Financial investigators analyze job postings to map corporate expansion, identify "key personnel" risk (such as high turnover in compliance/legal), and detect technical stacks or methodologies that a company may be trying to keep confidential.*

  * **Global Powerhouses (Broad Reach)**

      * [LinkedIn](https://www.linkedin.com/jobs/): The primary tool for mapping executive moves, corporate structure, and employee sentiment.
      * [Indeed](https://www.indeed.com): The largest global aggregator; excellent for tracking mass hiring in specific geographic regions.
      * [Glassdoor](https://www.glassdoor.com): Crucial for "inside-out" intelligence via employee reviews on management stability and salary structures.

  * **Niche & Technical Intelligence**

      * [Dice](https://www.dice.com): Specialized in tech; useful for uncovering a firm's software infrastructure (e.g., searching for "SWIFT specialist" or specific banking software skills).
      * [Xing](https://www.xing.com): Essential for intelligence in the DACH region (Germany, Austria, Switzerland), often revealing data not found on LinkedIn.
      * [Remote OK / FlexJobs](https://remoteok.com/): Useful for identifying companies moving towards decentralized operations, which can impact jurisdictional risk.

  * **Aggregators & Meta-Search**

      * [Google for Jobs](https://careers.google.com/jobs#!t=jobs+near+me): Uses AI to pull listings from thousands of smaller boards that might otherwise be missed.
      * [Adzuna](https://www.adzuna.com/): Provides deep labor market statistics and salary benchmarking data for economic analysis.
      
## [↑](#-table-of-contents) KYC PEP and Asset Tracing

### [↑](#-table-of-contents) People Investigations

*Focused on high-net-worth individuals, professional enablers, and proxy owners (strawmen).*

  * [LittleSis](https://littlesis.org/): A free database detailing the connections between powerful people and organizations. Excellent for mapping "crony capitalism."
  * [PIPL](https://pipl.com/): A leading identity resolution engine to find contact information and social profiles of financial targets.
  * [UserSearch](https://usersearch.com/)  - Professional username, email and phone research across public and premium data in one platform. Some username searches need no account; full access requires an approved professional account (18+), and premium data is paid.

### [↑](#-table-of-contents) PEP and Sanction Checklists

*Tools to identify Politically Exposed Persons (PEPs) and entities subject to international financial restrictions.*

  * [OpenSanctions](https://www.opensanctions.org/): A major open-source database of persons of interest, including sanctioned entities and PEPs worldwide.
  * [OFAC Sanctions List Search](https://sanctionssearch.ofac.treas.gov/): The official search tool for the US Department of the Treasury's sanctions list.
  * [EU Sanctions Map](https://www.sanctionsmap.eu/): An interactive tool providing data on all European Union sanctions regimes and listed persons.
  * [UN Security Council Consolidated List](https://www.un.org/securitycouncil/content/un-sc-consolidated-list): Includes all individuals and entities subject to measures imposed by the UN Security Council.

### [↑](#-table-of-contents) Vehicle and Automobile Research

*Used for tracing physical assets often used as stores of value or indicators of lifestyle incongruity.*

  * [VINAUDIT](https://www.vinaudit.com/): Provides vehicle history reports based on VIN (Vehicle Identification Number).
  * [CarVertical](https://www.carvertical.com/): Blockchain-based vehicle history reports, useful for verifying if a high-value asset was involved in fraud or theft.
  * [World VIN List](https://www.vindecoder.net/): A directory of VIN decoders for different manufacturers and countries.

### [↑](#-table-of-contents) Maritime and Shipping Finance

*Vessel tracking is key to investigating trade-based money laundering (TBML) and sanction-busting (STS transfers).*

  * [MarineTraffic](https://www.marinetraffic.com/): The most popular AIS tracking tool for real-time ship positions and port calls.
  * [Equasis](https://www.equasis.org/): A comprehensive database for ship safety and ownership information (requires free registration).
  * [Global Fishing Watch](https://globalfishingwatch.org/map/): Excellent for monitoring illegal, unreported, and unregulated (IUU) fishing, which is often linked to organized crime and illicit financial flows.

### [↑](#-table-of-contents) Aviation Tracking

*Corporate jets and private planes are prime assets for rapid movement of illicit capital and identifying executive travel patterns.*

  * [ADS-B Exchange](https://www.adsbexchange.com/): The world's largest source of unfiltered flight data. It does not censor the tracking of private/government aircraft.
  * [FlightRadar24](https://www.flightradar24.com/): User-friendly interface for real-time flight tracking and historical flight data.
  * [OpenSky Network](https://opensky-network.org/): A non-profit association providing open access to air traffic data for research purposes.
  * [Icarus (C4ADS)](https://c4ads.org/our_tools/icarus-flights/): A specialized tool for investigating aircraft ownership and flight patterns of illicit actors (often used by FININT professionals).
  
## [↑](#-table-of-contents) Markets and Economic Data

### [↑](#-table-of-contents) Economic Data and Statistics

*Global macroeconomic indicators used to identify regional financial risks, inflation patterns, and trade imbalances.*

  * [World Bank Open Data](https://data.worldbank.org/): Comprehensive platform for global development data, including GDP, debt levels, and financial inclusion statistics.
  * [IMF Data](https://www.imf.org/en/Data): International Monetary Fund’s primary source for global financial stability reports, exchange rates, and international liquidity data.
  * [FRED (Federal Reserve Economic Data)](https://fred.stlouisfed.org/): A database of over 800,000 economic data time series from 114 sources, essential for tracking US and international financial trends.
  * [UN Comtrade Database](https://comtradeplus.un.org/): Repository of official international trade statistics; vital for detecting Trade-Based Money Laundering (TBML) through price and volume anomalies.

### [↑](#-table-of-contents) Central Banking and Monetary Authorities

*Central Banks provide the authoritative datasets for monetary policy, financial stability reports, and authorized entity registers. They are essential for verifying the legitimacy of financial institutions and accessing macro-financial raw data.*

  * **Global Directories**

      * [BIS - Central Bank Hub](https://www.bis.org/cbanks.htm): A comprehensive directory maintained by the Bank for International Settlements, linking to all central banks worldwide.
      * [IMF Central Banking Directory](https://www.centralbanking.com/directory): Technical resources and data on monetary policy frameworks.

  * **High-Utility Data Portals**

      * [European Central Bank (ECB) Data Portal](https://data.ecb.europa.eu/): Excellent for API-accessible data on the Eurozone, including exchange rates and banking statistics.
      * [Federal Reserve Data (FRED)](https://fred.stlouisfed.org/): While already in Economic Data, it remains the gold standard for historical financial time series.
      * [Banco Central do Brasil - Dados Abertos](https://www.bcb.gov.br/acessoinformacao/dadosabertos): A benchmark for Open Data in FININT, providing APIs for everything from PIX statistics to authorized financial institutions.

### [↑](#-table-of-contents) Stock Markets and Commodities

*Tools to track corporate valuation, ownership shifts in public companies, and the flow of high-value raw materials.*

  * [Yahoo Finance](https://finance.yahoo.com/): Reliable entry-points for real-time stock quotes, historical data, and financial news.
  * [Google Finance](https://www.google.com/finance/): Reliable entry-points for real-time stock quotes, historical data, and financial news.
  * [Investing.com](https://www.investing.com/): Wide coverage of global indices, commodities (oil, gold, grains), and economic calendars.
  * [TradingView](https://www.tradingview.com/): Advanced charting platform used to visualize market volatility and correlate asset price movements with geopolitical events.
  * [EDGAR (SEC)](https://www.sec.gov/edgar/search/): The U.S. Securities and Exchange Commission database. Essential for deep-diving into public company filings (10-K, 10-Q) and institutional ownership (13F).

### [↑](#-table-of-contents) Cryptocurrency and Blockchain

*On-chain intelligence tools for de-anonymizing transactions, tracking "whale" movements, and identifying illicit wallet clusters.*

  * [Blockchain.com Explorer](https://www.blockchain.com/explorer): One of the most used explorers for Bitcoin, Ethereum, and Bitcoin Cash transactions.
  * [Etherscan](https://etherscan.io/): The definitive tool for investigating the Ethereum ecosystem, including Smart Contracts, ERC-20 tokens, and NFT ownership.
  * [Whale Alert](https://whale-alert.io/): Tracks and reports large transactions as they happen, often signaling major market shifts or the movement of hacked funds.
  * [WalletExplorer](https://www.walletexplorer.com/): A specialized Bitcoin block explorer that attempts to cluster addresses belonging to the same entity (e.g., exchanges, mixers, or marketplaces).
  * [Chainabuse](https://www.chainabuse.com/): A community-led platform to report and search for crypto scams, malicious addresses, and fraudulent schemes.
  
## [↑](#-table-of-contents) Financial Crime and Threat Intel

### [↑](#-table-of-contents) Data Breach and Leak Search

*Identifying leaked financial credentials, credit card dumps, and internal corporate documents exposed in breaches.*

  * [Have I Been Pwned](https://haveibeenpwned.com/): The standard for checking if an email or phone number has been compromised in known data breaches.
  * [DeHashed](https://www.dehashed.com/): A powerful asset for investigators to search through cracked databases for compromised accounts and linked identities (subscription required).
  * [Intelligence X (IntelX)](https://intelx.io/): A search engine and data archive that indexes the darknet, document leaks, and web history. Excellent for finding "deleted" financial leaks.
  * [Distributed Denial of Secrets (DDoSecrets)](https://ddosecrets.com/): A repository of leaked datasets from financial institutions, governments, and corporate entities, focusing on transparency and public interest.

### [↑](#-table-of-contents) Dark Web Search Engines

*Deep web indexing focused on illicit marketplaces, carding forums, and money laundering services.*

  * [Ahmia](https://ahmia.fi): A reliable index of Tor onion services that filters out "child abuse" content, making it safer for professional research.
  * [Aleph Open Search](https://open-search.aleph-networks.eu): A specialized search engine for the deep web that helps investigators find mentions of entities or wallet addresses in hidden forums.
  * [Torch](http://xmh57jrbeplmbit57gedn74v6kscc6f4f6s6p7fjk566s7l67yv7qgad.onion/): One of the oldest search engines on the Tor network (requires Tor Browser).

### [↑](#-table-of-contents) Financial Threat Intelligence

*Monitoring cyber-attacks targeting the financial sector, such as banking trojans, ATM malware, and SWIFT fraud.*

  * [Malware Patrol](https://www.malwarepatrol.net/): Provides specialized feeds for banking malware and ransomware, often used to protect financial infrastructure.
  * [Any.Run](https://app.any.run/): An interactive malware analysis sandbox. Useful for analyzing suspicious attachments or links in "phishing" emails targeting bank employees.
  * [Bad Packets](https://github.com/badpacketsllc): Real-time monitoring of botnets and cyber threats that may be targeting specific financial IPs.
  * [The Paypers](https://www.thepaypers.com/): While news-focused, it provides excellent intelligence on global payment fraud trends and digital identity theft.

### [↑](#-table-of-contents) Money Laundering and AML Resources

*Researching the typologies and legal frameworks used to combat illicit financial flows.*

  * [FATF-GAFI](https://www.fatf-gafi.org/): The Financial Action Task Force. Their "Mutual Evaluation Reports" and "High-Risk Jurisdictions" (Grey/Black lists) are essential for country-risk assessment.
  * [Basel AML Index](https://baselgovernance.org/basel-aml-index): An independent annual ranking that assesses the money laundering and terrorist financing risks around the world.
  * [Egmont Group](https://egmontgroup.org/): A global organization of Financial Intelligence Units (FIUs). Their resources provide insights into international information exchange on money laundering.
  * [ACAMS MoneyLaundering.com](https://www.moneylaundering.com/): The news arm of the Association of Certified Anti-Money Laundering Specialists; a prime source for enforcement actions and new AML regulations.

## [↑](#-table-of-contents) Data Mining and Analysis Tools

### [↑](#-table-of-contents) Financial Data Visualization

*Transforming raw transaction logs and corporate links into visual maps to identify money laundering patterns and shell company clusters.*

  * [Maltego](https://www.maltego.com/): The industry standard for link analysis. It has specific "transforms" for Bitcoin, companies, and social media to visualize complex networks.
  * [Gephi](https://gephi.org/): An open-source visualization and exploration software for all kinds of graphs and networks. Excellent for large financial datasets.
  * [Graphistry](https://www.graphistry.com/): A cloud-based platform that uses GPU acceleration to visualize massive amounts of financial data, making it easier to spot "needles in the haystack."
  * [Linkurious](https://linkurious.com/): A powerful tool often used by investigative journalists (like the ICIJ) to explore and visualize complex connections in neo4j databases.

### [↑](#-table-of-contents) Code and File Search

*Searching for leaked API keys, hardcoded banking credentials, or financial algorithms hidden in public repositories.*

  * [GitHub Search](https://github.com/search): The go-to for finding leaked credentials, configuration files, and proprietary financial scripts.
  * [PublicWWW](https://publicwww.com/): A "source code search engine" that allows you to find specific snippets of HTML, JS, or CSS. Useful for identifying all websites owned by the same fraudulent entity via tracking IDs.
  * [Sourcegraph](https://sourcegraph.com/): A robust tool for searching across millions of open-source repositories with advanced regex capabilities.
  * [Grep.app](https://grep.app/): A lightning-fast tool to search across half a million git repos, perfect for finding specific financial strings or wallet addresses.

### [↑](#-table-of-contents) Document and Slides Search

*Mining annual reports (10-K), investor presentations, and white papers for hidden financial insights.*

  * [SlideShare](https://www.slideshare.net/): Often used by executives for presentations that might contain sensitive internal structure or roadmap data not found in official filings.
  * [Scribd](https://www.scribd.com/): A massive library of documents where one can often find leaked court transcripts, corporate memos, and internal bank training manuals.
  * [FilePursuit](https://filepursuit.theproxy.ws/): A powerful file search engine to find PDF, XLS, and DOC files on the open web, essential for finding forgotten financial spreadsheets.
  * [PDF Search Engine](https://pdfsearchengine.net/): Specialized in locating PDF documents, ideal for hunting for "Consolidated Financial Statements."

### [↑](#-table-of-contents) Web History and Capture

*Preserving evidence of fraudulent websites, scam exchanges, or "boiler rooms" before they are taken down.*

  * [Wayback Machine (Archive.org)](https://archive.org/web/): The internet's digital library. Essential for seeing how a financial company's website looked before a scam was exposed.
  * [Archive.today](https://archive.ph/): A web archiving tool that takes a "snapshot" of a page. Unlike Wayback, it is excellent for capturing pages that might block bots or have heavy Javascript.
  * [Hunchly](https://hunch.ly/): A professional tool for OSINT investigators that automatically captures and organizes every page you visit during an investigation.
  * [CachedView](http://cachedview.com/): A single interface to search through Google Cache, Bing Cache, and the Wayback Machine simultaneously.

## [↑](#-table-of-contents) Learning and Community

### [↑](#-table-of-contents) Academic Resources and Grey Literature

*Papers, white papers, and research on illicit financial flows and anti-corruption.*

  * [SSRN (Social Science Research Network)](https://www.ssrn.com/): Search for "Money Laundering" or "Tax Evasion" to find high-quality academic papers on financial crime.
  * [Global Financial Integrity (GFI)](https://gfintegrity.org/reports/): Essential reports on trade-based money laundering, corruption, and illicit financial flows.
  * [TRAC (The Transactional Records Access Clearinghouse)](https://trac.syr.edu/): Data-heavy research on federal law enforcement, including financial crimes and IRS audits.
  * [The Sentry](https://thesentry.org/reports/): Investigative reports focusing on the link between dirty money and war crimes, perfect for deep asset tracing case studies.

### [↑](#-table-of-contents) FININT Blogs and News

*Specialized outlets for financial intelligence updates and enforcement actions.*

  * [OCCRP (Organized Crime and Corruption Reporting Project)](https://www.occrp.org/en): The gold standard for financial investigation stories and methodology.
  * [FinCEN Newsroom](https://www.fincen.gov/news-room): Official updates from the US Financial Crimes Enforcement Network.
  * [Kyc360](https://www.kyc360.com/): A leading platform for AML/KYC news, insights, and financial crime analysis.
  * [Naked Capitalism](https://www.nakedcapitalism.com/): Provides deep (and often cynical) analysis of finance, banking, and legal/ethical failures in the financial system.

### [↑](#-table-of-contents) Other Resources

*Curated OSINT foundations that support financial inquiries.*

  * [Bellingcat’s Online Investigation Toolkit](https://bit.ly/bcattools): A massive spreadsheet of general OSINT tools, including a section on financial and corporate tracking.
  * [OSINT Framework](https://osintframework.com/): A visual directory of OSINT tools; focus on the "Business Records" and "Digital Currency" branches.
  * [Journalist's Toolbox - Business & Economics](https://www.journaliststoolbox.org/category/business-economics/): Specialized resources for researching companies and financial data.
  * [OSINT Updates Newsletter](https://osintupdates.com/): A weekly digest that often includes new tools for corporate and crypto tracking.

### [↑](#-table-of-contents) Related Awesome Lists

*Lists that complement the FININT discipline.*

  * [awesome-threat-intelligence](https://github.com/hslatman/awesome-threat-intelligence): Focus on indicators of compromise, including banking trojans.
  * [awesome-blockchain](https://github.com/yjjnls/awesome-blockchain): Technical resources for understanding the underlying tech of digital assets.
  * [awesome-privacy](https://github.com/Lissy93/awesome-privacy/): Essential for OpSec (Operational Security) when conducting financial investigations.
  * [awesome-forensics](https://github.com/Cugu/awesome-forensics): Tools for digital evidence, useful when analyzing financial documents and devices.

## License

![cc license](http://i.creativecommons.org/l/by-sa/4.0/88x31.png)

This work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International](http://creativecommons.org/licenses/by-sa/4.0/) license.
