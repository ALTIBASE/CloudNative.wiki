질문: 약 100GB의 메모리 옵션으로 실험할때 실제 입력되는 테스트 데이터 row 건수가 몇건이나 될까요?

답변: 실행 log파일에서 "Number of Threads" 값이 실제 레코드의 수입니다. 
     
**- 아래는 0.5G테스트의 경우 수치 이기 때문에 100GB는 **
  **# of Record of 0.5G (3098816) * 200 =  619,763,200 (약 6억건)정도 추정됩니다.**


`Working Directory                 : HDB/APRE/MEMORY`
`Test Mode                         : Insert`
`Number of Threads                 :       64`
`Start Value                       :        0`
`Number of Transactions            :  **3098816**`
`Size   of Unit                    :     1000`
`Threshold(microsecond)            :    10000`
`Cap(TPS)                          :        0`
`User                              : SYS`
`Password                          : MANAGER`
`Option                            : DSN=localhost;PORT_NO=20300;CONNTYPE=1`
`Connection Elapsed                : 0.484926 second`
`Start Time                        : 2021/06/16 14:59:48.264233`
`End   Time                        : 2021/06/16 15:00:07.051487`
`Elapsed                           : 18.787254 second`
`Transactions per Second           : 164942.47 TPS`
`Minimum                           :     32 microseconds`
`Maximum                           : 148682 microseconds`
`Average                           :    386 microseconds`
`Number of Long Transactions       :   0.78% ( 24223 / 3098816 )``
`Working Directory                 : HDB/APRE/MEMORY`
`Test Mode                         : Insert`
`Number of Threads                 :       64`
`Start Value                       :        0`
`Number of Transactions            :  **3098816**`
`Size   of Unit                    :     1000`
`Threshold(microsecond)            :    10000`
`Cap(TPS)                          :        0`
`User                              : SYS`
`Password                          : MANAGER`
`Option                            : DSN=localhost;PORT_NO=20300;CONNTYPE=1`
`Connection Elapsed                : 0.484926 second`
`Start Time                        : 2021/06/16 14:59:48.264233`
`End   Time                        : 2021/06/16 15:00:07.051487`
`Elapsed                           : 18.787254 second`
`Transactions per Second           : 164942.47 TPS`
`Minimum                           :     32 microseconds`
`Maximum                           : 148682 microseconds`
`Average                           :    386 microseconds`
`Number of Long Transactions       :   0.78% ( 24223 / 3098816 )`

​