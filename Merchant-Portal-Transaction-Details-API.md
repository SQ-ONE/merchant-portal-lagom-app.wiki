# Merchant Portal APIs


#### 1. Get transaction details based on txn type like hold, fraud, etc

    GET  api/v1/merchantportal/txn/:txnType/:merchantId/:partnerId


Response

    [
      {
		"txnId": "TXN8",
		"caseRefNo": "67887",
		"txnTimestamp": "2020-05-14T14:18:01.522344",
		"txnAmount": 300,
		"ifrmVerdict": "OTP",
		"investigationStatus": "Open",
		"channel": "ch123",
		"txnType": "cASH",
		"responseCode": "00,Accepted",
	}
    ]


#### 2. Fetch search results based on channel, response code, amount, txn type, txn timestamp

    POST  api/v1/merchantportal/txn/:txnType/:merchantId/:partnerId
    
   Request

    {
	    "filterCondition":
	                        {
				  "key":"channel",
				   "condition":"EQUAL",
				   "value":"upi"
			       }	
		     
     }
  
Response

     [
       {
		"txnId": "TXN8",
		"caseRefNo": "67887",
		"txnTimestamp": "2020-05-14T14:18:01.522344",
		"txnAmount": 300,
		"ifrmVerdict": "OTP",
		"investigationStatus": "Open",
		"channel": "ch123",
		"txnType": "cASH",
		"responseCode": "00,Accepted",
	},
        {
		"txnId": "TXN9",
		"caseRefNo": "67887",
		"txnTimestamp": "2020-05-14T14:18:01.522344",
		"txnAmount": 300,
		"ifrmVerdict": "OTP",
		"investigationStatus": "Open",
		"channel": "ch123",
		"txnType": "cASH",
		"responseCode": "00,Accepted",
	},
        {
		"txnId": "TXN10",
		"caseRefNo": "67887",
		"txnTimestamp": "2020-05-14T14:18:01.522344",
		"txnAmount": 300,
		"ifrmVerdict": "OTP",
		"investigationStatus": "Open",
		"channel": "ch123",
		"txnType": "cASH",
		"responseCode": "00,Accepted",
	}
      ]


#### 3. Fetch merchant transaction details

    GET api/v1/merchantportal/txn/:txnType/:txnId/:merchantId/:partnerId

Response

    {
      "txnDetails": 
          {
            "channel": "atm",
            "customerId": "2",
            "txnId": "b0",
            "txnAmount": 32,
            "txnTimestamp": "2019-10-16 11:13:39",
            "ifrmVerdict": "Stop",
            "instrument": "visa card",
            "location": "Mumbai"
          }
      "caseDetails": {
            "txnResult": "Marked for review ",
            "violationDetails": "txn risk score greater than 75",
            "txnId": "b0",
            "txnAmount": 32,
            "txnTimestamp": "2019-10-16 11:13:39",
            "investigatorComment":"Customer provided the evidence",
            "caseId":"8767858",
            "investigationStatus": "Open"
      }
       "caseLogDetails": [
              { 
                 "logName":"case created",
                 "logValue":"Case was created by iFRM"
              },
              { 
                 "logName": "case assigned",
                 "logValue": "Case assigned to maker for investigation"
              },
              { 
                 "logName":"case closed",
                 "logValue":"Case was closed by checker"
              }
          ]
  
    }

#### 4. Get the txn search criteria list
    GET  api/v1/merchantportal/search/list/:partnerId

Response

        {
	"txnSearchCriteria": [{
		"value": "Channel",
		"key": "channel"
	}, {
		"value": "Response Code",
		"key": "responseCode"
	}, {
		"value": "Transaction Amount",
		"key": "txnAmount"
	}, {
		"value": "Transaction Date",
		"key": "txnTimestamp"
	}, {
		"value": "Transaction Type",
		"key": "txnType"
	}]
}

