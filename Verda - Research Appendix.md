# Verda research appendix (23 December 2026)

Verda announces its figures in US dollars. Its own release converts $189m to €163m, which implies about $1.16 per euro (22 Sep 2026). I found no audited accounts for Verda; its Finnish statutory filings are not in the sources I could access.

## A. Lightspeed portfolio check

Verda is not on Lightspeed's published company list ([lsvp.com/companies.md](https://www.lsvp.com/companies.md), checked 23 Dec 2026). Lightspeed is also absent from every disclosed Verda round:

- **Seed:** J12 Ventures, plus angels.
- **Series A, Sep 2025:** byFounders, Tesi, Varma, Skaala, Lifeline Ventures and others.
- **Apr–Jul 2026 round:** equity led by Lifeline Ventures; debt from Nordea, OP, Danske, Norion and the Nordic Investment Bank.
- **Series B, Sep 2026:** led by Emergence Capital, with MUFG Innovation Partners, Supermicro, Varma, Lifeline, ENDUR, 6 Degrees Capital, byFounders and Tesi.

Sources: [Verda, 22 Sep 2026](https://verda.com/blog/verda-raises-189m); [Verda, Jul 2026](https://verda.com/blog/nib-funding-155m); [Verda seed announcement](https://verda.com/blog/verda-formerly-datacrunch-usd13-million-seed-funding).

## B. Traction timeline (all company-reported unless noted)

| Date | Figure | Source |
|---|---|---|
| Sep 2025 | $64m Series A (€55m, equity and debt) | [SiliconANGLE](https://siliconangle.com/2025/09/08/datacrunch-raises-64m-build-european-based-ai-hyperscaler-using-green-energy/) |
| Apr 2026 | $117m round, later extended to $155m with debt | [Tech.eu](https://tech.eu/2026/04/24/verda-raises-117m-to-scale-ai-cloud-infrastructure-built-on-clean-nordic-power); [Verda](https://verda.com/blog/nib-funding-155m) |
| 15 Jun 2026 | $100m run-rate, up 10x in 18 months; 130+ staff | [Verda](https://verda.com/blog/100m-revenue-run-rate) |
| Jul 2026 | $165m run-rate | [Verda](https://verda.com/blog/verda-raises-189m) |
| Jan–Jul 2026 | Run-rate "roughly doubling", cash-flow positive (lead investor's statement) | [Emergence Capital](https://www.emcap.com/thoughts/our-investment-in-verda-a-full-stack-ai-cloud) |
| 22 Sep 2026 | $189m raise at a valuation above $1bn; more than $450m raised in total (equity and debt); ~250 staff | [Verda](https://verda.com/blog/verda-raises-189m) |
| Sep 2026 | Targets more than 250 MW by 2027; seeks up to $1.5bn this year and $10bn by 2027 (Bloomberg interview) | [Channel Insider](https://www.channelinsider.com/ai/news-verda-189m-ai-cloud-funding-finland-emea/) |

**Conflict to resolve:** the run-rate was $100m in mid-June and $165m in July. That is a ~65% rise in about a month.

## C. My calculations

- **Valuation multiple:** $1bn ÷ $165m ≈ 6.1x the July run-rate. This is a floor, because the valuation was reported only as "over $1bn".
- **Share of EU capacity:** 250 MW ÷ ~2,000 MW (EU AI capacity in 2026, per [Bruegel](https://www.bruegel.org/policy-brief/how-can-europe-address-its-pressing-ai-compute-infrastructure-shortfall)) ≈ 12%.
- **Capital cost per MW:** Epoch AI estimates Nebius's Mäntsälä site at $2.8bn for 75 MW of IT power, about $37m per MW ([Epoch AI](https://epoch.ai/data/ai-data-centers/directory/nebius-mantsala)). Applying that to 250 MW gives roughly $9bn of capex. This is a cross-check against Verda's $10bn funding goal, not a forecast.
- **Thesis-fail thresholds** (utilisation below ~70%, debt at the top of the 10–17% range) are my own judgement.

## D. Competitive context

- **Nebius:** listed and Amsterdam-based. It is tripling its Mäntsälä, Finland site to 75 MW and building a 310 MW site in Lappeenranta, Finland ([Nebius](https://nebius.com/newsroom/nebius-to-construct-310-mw-ai-factory-in-finland)).
- **Listed neoclouds** (CoreWeave, Nebius, IREN) were down an average of ~72% from their 2026 peaks by 30 Nov 2026 ([market note](https://markets.digantdc.com/downloads/neocloud-sector-overview-2026-11.pdf)). This is secondary data, so verify it against market prices.
- **Borrowing costs:** neoclouds without investment-grade ratings borrow at 10–17% against GPU collateral ([Investing.com analysis](https://www.investing.com/news/stock-market-news/nvidias-credit-downgrade-tightens-financing-risks-for-neoclouds-analysis-93CH-5100923)).
- **Public policy:** the EU's AI Gigafactories call targets more than €30bn of investment, with awards in early 2027 ([European Commission](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_1708)).

## E. Diligence questions for management

1. What caused the jump from $100m to $165m in run-rate between June and July: new capacity, a single contract, or a change in definition?
2. What is utilisation by GPU generation (H100/H200, B200/B300, VR200), and how much revenue is on reserved contracts versus on demand?
3. What are gross margin and EBITDA per MW, and what is the depreciation policy for GPUs?
4. What share of revenue comes from the top 10 customers, and what are their contract lengths and exit terms?
5. How will the 250 MW be funded (equity, debt, vendor finance, leases)? What are the rates, covenants and collateral terms?
6. How many MW are live today, and how many are secured with grid connections and signed power contracts?
7. Are there audited FY2025 accounts, and how does statutory revenue reconcile to the run-rate figures?
8. Where does Verda win against Nebius, CoreWeave and the hyperscalers, and is it bidding for EU gigafactory awards?
