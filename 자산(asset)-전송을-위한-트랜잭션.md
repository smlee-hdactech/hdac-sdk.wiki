## 자산 전송을 위해 필요한 정보
### 전송할 주소와 자산양

### issue txid 와 multiple

### unspent 트랜잭션 정보

### private key와 private key를 위한 helper

### 지갑 주소를 위한 helper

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
