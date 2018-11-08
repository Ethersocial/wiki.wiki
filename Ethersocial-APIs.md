이 위키는 이더소셜 API 규약에 대한 문서입니다.

## Account APIs
### Get Balance
API
<pre><code>https://rpc.ethersocial.net/account/balance/address/0xddbd2b932c763ba5b1b7ae3b362eac3e8d40121a?tag=latest&apikey=YourApiKeyToken</pre></code>

Result
<pre><code>{"status":"1","message":"OK","result":"657442832174589898951364"}</pre></code>




## Transactions
### Get Transactions
API
<pre><code>https://api.ethersocial.net/transactions?limit=50&address=0x669c63322fbf820f6e89891ee237a49874b200f1</pre></code>

Result
<pre><code>{  
   "docs":[  
      {  
         "operations":[  
            {  
               "_id":"5bd6c309354a554be0119151",
               "transactionId":"0x6ea213e44ee666e39b902002c9bbbde5b83d688ef669385a0a03fc40cba32a35-0",
               "contract":{  
                  "verified":true,
                  "enabled":true,
                  "_id":"5aa5901a1125720640038946",
                  "address":"0x4470bb87d77b963a013db939be332f927f2b992e",
                  "symbol":"ADX",
                  "decimals":4,
                  "totalSupply":"0",
                  "name":"AdEx"
               },
               "value":"50000"
               "to":"0x984842ae94ed2671884ec1ff31c99d40ae53ff27",
               "from":"0x669c63322fbf820f6e89891ee237a49874b200f1",
               "type":"token_transfer"
            }
         ],
         "contract":null,
         "_id":"0x6ea213e44ee666e39b902002c9bbbde5b83d688ef669385a0a03fc40cba32a35",
         "blockNumber":6604251,
         "timeStamp":"1540801368",
         "nonce":1,
         "from":"0x669c63322fbf820f6e89891ee237a49874b200f1",
         "to":"0x4470bb87d77b963a013db939be332f927f2b992e",
         "value":"0",
         "gas":"144000",
         "gasPrice":"21000000000",
         "gasUsed":"53462",
         "input":"0xa9059cbb000000000000000000000000984842ae94ed2671884ec1ff31c99d40ae53ff27000000000000000000000000000000000000000000000000000000000000c350",
         "error":"",
         "id":"0x6ea213e44ee666e39b902002c9bbbde5b83d688ef669385a0a03fc40cba32a35"
      }
}
</pre></code>
