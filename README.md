# Epigenome Switchboard: hub

**Archived (January 2027).** This project is no longer maintained, and its servers are no longer running. It led to [BEDbase](https://bedbase.org), which is where this work continues.

The Epigenome Switchboard (episb, 2018-2019) was a web app and API for combining epigenome data from many databases. Its main idea was to map the regions from every experiment onto shared, predefined sets of regions, so that experiments could be compared directly.

<img src="docs/img/database_components.svg" alt="Diagram of the hub, the data providers and the vocabulary server" width="500">

It had three parts:

- **Vocabulary server**: shared terms for describing data, in [databio/bioterms](https://github.com/databio/bioterms).
- **Data providers**: servers that held the regions and their values, in [databio/episb-provider](https://github.com/databio/episb-provider).
- **Hub** (this repo): a web page and API that sent queries to one or more data providers.

## Docs

These describe the system as it was designed. Some parts were never finished.

- [Why and how to normalize regions to a shared set](docs/howto-normalize.md)
- [Query types](docs/howto-query-provider.md)
- [How the data was organized](docs/data-organization.md)
- [Data provider API](docs/provider-api.md)
- [How to build a data provider](docs/howto-build-provider.md)
- [FAQ](docs/faq.md)

## Running the code

The hub is a Flask app. It needs a running data provider, whose address goes in `episb-hub.cfg`:

```
Providers:
  DefaultProvider: <address of the data provider>

HubServer:
  ServerHost: <address of this hub>
  ServerPort: <port>
```

Start it with:

```
FLASK_APP="main.py" flask run
```
