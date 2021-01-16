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
    codeHash: '0x5cc4c841e8ccf0b0fb3334c7903e72da399c3fa9815c07b96c529738c3807353',
    hashType: 'type',
    args: '',
}

const OrderBookDep = {
    outPoint: { txHash: '0x20beb6d0d44f6c939f47b6eebda3da6d48af43be567d2faac8f9db9c426d9eaa', index: '0x0' },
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
    "issuerLockHash": "0x8462b20277bcbaa30d821790b852fb322d55c2b12e750ea91ad7059bc98dda4b",
    "info": {
      "symbol": "ckETH",
      "name": "ckETH",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0xe18b390fbeffbe7c7a03119b54a6493d29ea428d2e1dda3efa016110c0cc1125",
    "info": {
      "symbol": "ckDAI",
      "name": "ckDAI",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0x1e9d753bd0e2ef727cc32f31daa6d4f93c0130833dd7b176ce79eaa5442d32ec",
    "info": {
      "symbol": "ckUSDT",
      "name": "ckUSDT",
      "decimals": 6
    }
  },
  {
    "issuerLockHash": "0x9c3da505eac9e15cb7986c064728a130e75ab746416be0debf593e9e54f19464",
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
