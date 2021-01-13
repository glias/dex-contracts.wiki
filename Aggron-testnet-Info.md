```js
const CKB_NODE_URL = 'http://121.196.29.165:8114/rpc'

const CKB_INDEXER_URL = 'http://121.196.29.165:8114/indexer'

const EXPLORER_URL = 'http://121.196.29.165:3000/aggron/'

const DEX_SERVER_URL = 'http://121.196.29.165:3030/'

const FORCE_BRIDGER_SERVER_URL = 'http://121.196.29.165:3003'

const SUDTDep = {
    outPoint: { txHash: '0xe12877ebd2c3c364dc46c5c992bcfaf4fee33fa13eebdf82c591fc9825aab769', index: '0x0' },
    depType: 'code',
}

const OrderBookLockScript = {
    codeHash: '0xccb2a529cf5d8d1f4713b2711e443f9cec62baed84da77019c776c65845bba48',
    hashType: 'type',
    args: '',
}

const OrderBookDep = {
    outPoint: { txHash: '0x4a1be94b4ff5f8d6e33cc38f3fa94171509b06e7ab5681e6fca8048d1d9604ee', index: '0x0' },
    depType: 'code',
}

const SUDT_LIST = [
  {
    "issuerLockHash": "0x6fe3733cd9df22d05b8a70f7b505d0fb67fb58fb88693217135ff5079713e902",
    "info": {
      "symbol": "GLIA",
      "name": "Gliaswap Test Token",
      "decimals": 8
    }
  },
  {
    "issuerLockHash": "0xb9bd13d1714ce30c30aff25565e062fb2e94fac8c3e907494ad3108a1e92a4eb",
    "info": {
      "symbol": "ckETH",
      "name": "ckETH",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0x98e36f9839717939ead871a687ce4b50f5f256baa843862ea5c0a2892e2113a2",
    "info": {
      "symbol": "ckDAI",
      "name": "ckDAI",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0x4bfdb5f237b20133c18444974b65238404098ae37b2b710263ee95e0fe7c2552",
    "info": {
      "symbol": "ckUSDT",
      "name": "ckUSDT",
      "decimals": 6
    }
  },
  {
    "issuerLockHash": "0xd4732210ef6cfa5f61d9eee08fa1ca7a413f5bf8471b42a87f2d158b54b210bb",
    "info": {
      "symbol": "ckUSDC",
      "name": "ckUSDC",
      "decimals": 6
    }
  }
]

const ERC20_ETH = {
    tokenName: 'ETH',
    decimals: 18,
    address: '0x0000000000000000000000000000000000000000',
}

const ERC20_DAI = {
    tokenName: 'DAI',
    decimals: 18,
    address: '0xC4401D8D5F05B958e6f1b884560F649CdDfD9615',
}

const ERC20_USDT = {
    tokenName: 'USDC',
    decimals: 6,
    address: '0x1cf98d2a2f5b0BFc365EAb6Ae1913C275bE2618F',
}

const ERC20_USDC = {
    tokenName: 'USDT',
    decimals: 6,
    address: '0x1F0D2251f51b88FaFc90f06F7022FF8d82154B1a',
}
```
