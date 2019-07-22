For each transaction initiated from Koha we send the following:

```
{
        credentials => {
            subject => {
                subjectType => 'CapitaPortal',
                identifier  => $Pay360PortalID,       # Plugin Configuration
                systemCode  => 'SCP'
            },
            requestIdentification => {
                uniqueReference => $requestGUID,      # Unique Random ID for just this HTTP request cycle
                timeStamp       => $timeStamp
            },
            signature => {
                algorithm => 'Original',
                hmacKeyID => $Pay360HMACID,           # Plugin Configuration
                digest    => $currentDigest           # Generated via Config + Timestamp + Request Details
            },
        },
        requestType => 'payOnly',
        requestId   => $transactionGUID,              # Unique Random ID for the 'Transaction', generated and stored in Koha
        routing     => {
            returnUrl => $returnURL,                  # Koha base url + Plugin configuration + Digests
            backUrl   => $cancelURL,                  # Koha base url + Plugin configuration + Digests
            siteId    => $Pay360SiteID,               # Plugin Configuration
            scpId     => $Pay360PortalID,             # Plugin Configuration
        },
        panEntryMethod => 'ECOM',
        billing        => {
            cardHolderDetails => {
                cardHolderName => $borrower->firstname . " "
                  . $borrower->surname,
                contact => {
                    email => $borrower->email
                }
            }
        },
        sale => {
            saleSummary => {
                description        => 'Library Payment',
                amountInMinorUnits => $sum_amountInMinorUnits,
            },
            items => {
                item => $items
            }
        }
    }
```

For each accountline being paid in Koha via Capita Pay360 we send the following:

