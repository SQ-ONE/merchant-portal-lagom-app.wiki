
#### 1. Get Merchant Risk List Type API

    GET   /api/v1/merchantportal/risksetting/merchant/:merchantId/partner/:partnerId

Response

   `{ "merchantId": "merchantId123",
  "oldRisk":"Medium",
  "updatedRisk": "High",
  "approvalFlag": "pending" 
}`

#### 1. Updated Merchant Risk List Type API

    POST   /api/v1/merchantportal/risksetting/merchant/:merchantId/partner/:partnerId


Request

     `{
       "merchantId": "merchantId123",
       "oldRisk":"Medium",
       "updatedRisk": "High" 
      }`

Response

   ` {
       "merchantId": "merchantId123",
"oldRisk":"Medium",
       "updatedRisk": "High",
       "approvalFlag": "pending" 
    }`


#### 3.  Get Merchant Business Impact

    `GET   /api/v1/merchantportal/merchant/business/merchantId/:merchantId/partner/:partnerId`

Response

    {
	"businessImpact": {
		"merchantId": "mer123",
		"low": {
			"paymentBlock": 10,
			"paymentInReview": 50,
			"paymentAllow": 40
		},
		"medium": {
			"paymentBlock": 10,
			"paymentInReview": 50,
			"paymentAllow": 40
		},
		"high": {
			"paymentBlock": 10,
			"paymentInReview": 50,
			"paymentAllow": 40
		}
	}
}


#### 4. Login

    POST   /api/v1/merchantportal/login

Request

    {
      "userName":"testUser",
       "partnerId": 1,
      "password":"validpassword"
    }

Response

    {
      "merchantId": 1,
      "partnerId": 1,
      "userName": "admin",
      "marchentName":"Dmart",
      "mccCode": 1234,
      "isLoginActive":true
    }

Response header 

      Set-Cookie = authToken =eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyTmFtZSI6IjEyMzQ1Njc4OTAiLCJlbWFpbCI6IkpvaG5kb2VAbWFpbC5jb20ifQ.k_Lq0FQzKb2FdHuEc0RGoNgRidEH9fuYbRRV1jVe2OE;
      Max-Age = 600



#### 5. Logout

    POST   /api/v1/merchantportal/logout

Request

    {
      "userName":"testUser",
       "partnerId": 1
    }

Response

    200


#### 6. Flag Values

`
Approve -> updatedRisk   
Reject  -> oldRisk
Pending -> oldRisk
`


#### 7. Get Partner Id

    GET   /api/v1/merchantportal/getPartners

Response

    [{
    "id": 1,    
     "partnerName": "JIO"
    },
    {
    "id": 2,    
     "partnerName": "UB"
     
    }]