<p align="center"><img src="art/header.png" alt="Logo"></p>

<div align="center">

# The Official PERSCOM Zapier Integration

The PERSCOM Zapier Integration connects your PERSCOM personnel data to Zapier and the 6,000+ applications it supports, so you can automate the management of your personnel records.

[![Test Suite](https://github.com/DeschutesDesignGroupLLC/perscom-zapier/actions/workflows/tests.yml/badge.svg)](https://github.com/DeschutesDesignGroupLLC/perscom-zapier/actions/workflows/tests.yml)

[Documentation](https://docs.perscom.io)

</div>

## Introduction

[Zapier](https://zapier.com) lets you build automated workflows across thousands of applications. This integration adds [PERSCOM](https://perscom.io) to Zapier, so your personnel data can be part of those workflows.

## Features

- OAuth 2.0 authentication against your PERSCOM dashboard, with automatic token refresh
- **User** resource:
  - List users
  - Find a user by search value
  - Get a user by ID
  - Create a user (name and email)
- **Update User** action that applies a JSON payload to an existing user

## Requirements

- Node.js 18 or later
- The [Zapier Platform CLI](https://github.com/zapier/zapier-platform/tree/main/packages/cli)
- A PERSCOM account with an OAuth client created for Zapier (client ID and client secret)

## Configuration

When connecting a PERSCOM account in Zapier, you will be asked for:

| Field         | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| Dashboard URL | Your PERSCOM dashboard domain, without `https://` or trailing paths |
| PERSCOM ID    | Your PERSCOM ID                                                      |
| Client ID     | The client ID of the OAuth application you created for Zapier       |
| Client Secret | The client secret of the OAuth application you created for Zapier   |

The integration reads the PERSCOM API host from the `API_URL` environment variable. For local testing, set `API_URL`, `CLIENT_ID` and `CLIENT_SECRET` in a `.env` file at the repository root.

## Getting Started

1. Install the Zapier Platform CLI and log in:

```bash
# Install the CLI globally
npm install -g zapier-platform-cli

# Set up authentication to Zapier's platform with a deploy key
zapier login
```

2. Install the dependencies:

```bash
npm install
```

3. Run the tests:

```bash
zapier test
```

4. Upload the app to your private Zapier app repository:

```bash
zapier push
```

## Documentation

Visit the [PERSCOM documentation](https://docs.perscom.io) to get started.

## Contributing

See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for details about contributing.

## Support

- Deschutes Design Group: [deschutesdesigngroup.com](https://deschutesdesigngroup.com)
- PERSCOM: [perscom.io](https://perscom.io)
- Documentation: [docs.perscom.io](https://docs.perscom.io)

## License

Released under the MIT License. Copyright (c) Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md).
