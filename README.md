# Blockchain E-Voting System

# Blockchain E-Voting System

A decentralised e-voting system with a Django web app. Solidity smart 
contracts on Polygon record the votes and enforce the voting rules:

- Only wallets on the allowed list can vote, and only admins can add or remove them
- Each allowed voter can vote once per pool, while the pool is open
- Admins cannot vote
- A pool needs at least two candidates and a valid start and end time

Results can be publicly verified on Polygon.
## Features
- Email login with two-factor verification (authenticator app or email code)
- Password reset
- Separate voter and admin areas
- Timed voting pools with an allowed-voter list
- MetaMask wallet connection
- Cancelling a pool or replacing an admin needs 2 of 3 admins to approve

## Tech stack
Python, Django, PostgreSQL / SQLite, Solidity, Hardhat, Web3.py, Ethers.js, 
Polygon (via Alchemy)

## Run locally
```
git clone https://github.com/MarwanGithub/E-voting.git
cd E-voting
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
If `psycopg2` fails to install, use `psycopg2-binary` in `requirements.txt`.

Voting also needs the contracts in `blockchain/` deployed, and a `.env` file:
```
SECRET_KEY=your-secret-key
DEBUG=True
WEB3_NODE_URL=your-node-url
VOTING_CONTRACT_ADDRESS=0x...
ADMIN_CONTRACT_ADDRESS=0x...
```

## Team
Graduation project, Nile University, 2025, built with 
[MazenELsayed442](https://github.com/MazenELsayed442). I led the backend.
