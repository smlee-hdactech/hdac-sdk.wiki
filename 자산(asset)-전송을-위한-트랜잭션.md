## 자산 전송을 위해 필요한 정보
### 전송할 주소와 자산양
자산을 송금할 주소와 양을 사용자 임의로 선정

### issue txid 와 multiple
자산을 발행했을 때에 발생한 트랜잭션의 ID
rpc method 중 listassets 이나 issue 명령을 구할 수 있음.

### unspent 트랜잭션 정보
utxo로 검색된 이전 트랜잭션에 대한 정보
* unspent script pubkey : vin의 증명으로 사용할 utxo에 대한 pubkey, P2PKH 형식의 스크립트를 위해 사용.
* unspent txid : 이전 트랜잭션 ID
* unspent script vout : utxo로 사용할 vout의 인덱스
* unspent quantity : 이전 트랜잭션에 대해 사용 가능한 자산량
* unspent redeem script : vin의 증명으로 사용할 utxo에 대한 redeem script, P2SH 형식의 스트립트를 위해 사용. multisig용.

### private key와 private key를 위한 helper
* private key : createpair 명령을 통해 생성된 private key 문자열 
* prviate key 처리를 위한 helper 인스턴스 : private key처리를 위해서 blockchain parameter의 "private-key-version" 과 "address-checksum-value" 을 넘겨주는 역할

### 지갑 주소를 위한 helper
지갑 주소 처리를 위해서 blockchain parameter의 "address-pubkeyhash-version", "address-scripthash-version", "address-checksum-value" 을 넘겨주는 역할

## 자산 전송을 위한 raw transaction의 hex string을 넘겨주는 함수
```
std::string createAssetSendTx(const std::string& toAddr, double quantity,
                         const std::string& issueTxid, int multiple,
                         const std::string& unspentScriptPubKey, const std::string& unspentTxid, uint32_t unspentVOut,
                         double unspentQty, const std::string &unspentRedeemScript,
                         const std::string& privateKey, const IPrivateKeyHelper& privateHelper, const IWalletAddrHelper &walletHelper);
```
## createAssetSendTx 함수에 넘겨줄 인자를 구하는 과정
* private key와 지갑 주소값(${walletAddress})을 얻는다.
    * createkeypairs 명령을 통해 두 값을 얻는다.
    * createkeypairs 함수를 통해 두 값을 얻는다.
* 다음 rpc 명령을 통해 unspentScriptPubKey, unspentTxid, unspentVOut, unspentRedeemScript 값을 가져온다. 결과값에서 scriptPubKey, txid, vout 키에 대한 값을 찾는다.
    * assets 내의 값에서 name 인자가 전송하려는 자산의 이름과 동일해야 한다.
    * assets 내의 값에서 qty를 통해 unspentQty을 구한다.
```
listunspent minconf maxconf '["${walletAddress}"]'
```
* 다음 명령을 통해 ${assetName}에 대한 발행 txid 와 multiple 값을 가져온다. 결과값에서 issuetxid 와 multiple 키에 대한 값을 찾는다.
```
listassets ${assetName}
```