```js
const CKB_NODE_URL = 'http://121.196.29.165:8114/rpc'

const CKB_INDEXER_URL = 'http://121.196.29.165:8114/indexer'

const EXPLORER_URL = 'http://121.196.29.165:3000/aggron/'

const DEX_SERVER_URL = 'http://121.196.29.165:3030/'

const FORCE_BRIDGER_SERVER_URL = 'http://121.196.29.165:3003'

const GliasTypeScript = {
    codeHash: '0xc5e5dcf215925f7ef4dfaf5f4b4f105bc321c02776d6e7d52a1db3fcd9d011a4',
    hashType: 'type',
    args: '0x6fe3733cd9df22d05b8a70f7b505d0fb67fb58fb88693217135ff5079713e902',
}

const SUDTDep = {
    outPoint: { txHash: '0xe12877ebd2c3c364dc46c5c992bcfaf4fee33fa13eebdf82c591fc9825aab769', index: '0x0' },
    depType: 'code',
}

const OrderBookLockScript = {
    codeHash: '0x279bee9fa98959029766c0e0ce19cd91b7180fd15b600a9e95140149b524c53b',
    hashType: 'type',
    args: '',
}

const OrderBookDep = {
    outPoint: { txHash: '0xca5a05802b7f93f4f3b5f371df0c7b6d5a05104563aabfa339747f78793b32f6', index: '0x0' },
    depType: 'code',
}

const NewOrderBookLockScript = {
    codeHash: '0xeecb069a62e02582a3e817dd33624462b6a57ab86addf5c8e20916ffb0d38e6d',
    hashType: 'type',
    args: '',
}

const NewOrderBookDep = {
    outPoint: { txHash: '0x3f0076b57787b5a911c0b9802f348b301c28b7c14c88149b18ea6d532d00fcc7', index: '0x0' },
    depType: 'code',
}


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

const SHADOW_ERC20_SUDT = [
  {
    "issuerLockHash": "0x870f906f90e26b81e51fee1d028d0876073961ec5065ed9bc5ec37785dda5f61",
    "info": {
      "symbol": "ckETH",
      "name": "ckETH",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0x18853fd62c15dff4b3b167537ad46da920b1dee9a6a0129f5c019a9fd8e05bb5",
    "info": {
      "symbol": "ckDAI",
      "name": "ckDAI",
      "decimals": 18
    }
  },
  {
    "issuerLockHash": "0x959438c314d991d436dcb6e0ba9a5ce88a57a80a61becd5771b54f0d499464da",
    "info": {
      "symbol": "ckUSDC",
      "name": "ckUSDC",
      "decimals": 6
    }
  },
  {
    "issuerLockHash": "0xe13911cca4f0f22164f033bc99c6b933708972070745024480b1e79d8f81ae05",
    "info": {
      "symbol": "ckUSDT",
      "name": "ckUSDT",
      "decimals": 6
    }
  }
]
```
