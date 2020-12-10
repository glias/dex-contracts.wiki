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
  codeHash: '0xd3e1c2da541fa74b48e95378753a6e99166a8dc4c4d1b46f714615732460f48a',
  hashType: 'type',
  args: '',
}

const OrderBookDep = {
  outPoint: { txHash: '0x5aabcb08b8ea52f6a46f4d878b8ff9534ed8d2a5003920d70d1ad400c268a7d3', index: '0x0' },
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
```