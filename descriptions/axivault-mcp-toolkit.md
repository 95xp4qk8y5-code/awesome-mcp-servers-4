## Overview

AxiVault Security & DeFi MCP is an open-source Python 3.10+ Model Context Protocol server for developers and autonomous agents working with Ethereum, EVM rollups, software supply chains and x402 payment-gated APIs. The local stdio package uses only the Python standard library and runs on Linux, macOS and Windows without API keys or accounts.

## Local and remote tools

- `audit_evm_bytecode_local`: offline Cancun and Pectra EVM bytecode disassembler that detects 23-byte `0xef0100` EIP-7702 delegations, extracts EIP-1967 proxy storage slots and 4-byte selectors, and flags `SELFDESTRUCT`, `DELEGATECALL`, `CALLCODE` and `ORIGIN` opcodes.
- `audit_mcp_tool_poisoning_local`: offline scanner for MCP `tools/list` payloads and JSONL transcripts that catches hidden bidirectional or zero-width Unicode characters, prompt-injection directives, credential path exfiltration and inline Base64 bloat.
- `audit_supply_chain_osv_epss_local`: vulnerability check combining OSV.dev advisories with FIRST.org EPSS 30-day exploitation probabilities across npm, PyPI, Cargo, Go and Maven packages.
- `preflight_x402_endpoint_local`: HTTP 402 `PAYMENT-REQUIRED` quote verifier with private-network SSRF blocking before an agent signs a USDC payment authorization.
- `preview_x402_sample` and hosted Streamable-HTTP gateway (`https://x402.0xyyf.com/mcp`): free live sample previews across 21 Web3 security and DeFi feeds (ERC-7579 smart-account modules, ERC-4626 vaults, ERC-8183 escrows, ERC-8004 agent identities, BTCfi pegs, CDP stability pools, CLMM LP fees and lending kinks), with optional parameterized calls priced at 0.05 Base USDC per request via x402 (as of December 2026).

## Licence and setup

The local stdio server and agent skill manifests at https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit are released under the MIT licence. Run it locally with `uvx` or connect an MCP client directly to https://x402.0xyyf.com/mcp (`MCP 2026-07-28`, documentation at https://x402.0xyyf.com/docs).
