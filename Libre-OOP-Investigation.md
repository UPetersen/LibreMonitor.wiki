The following paragraphs describe an investigation into temperature dependance of the Freestyle Libre data.

# Method 


[SwiftLibreOOPWeb](https://github.com/dabear/SwiftLibreOOPWeb) by @dabear allows to feed the original Abbott algorithm with real data from a sensor and then returns the correct glucose value(s). But SwiftLibreOOPWeb can also be fed with artificial data to investigate how the Abbott algorithm works. This is used for the following analyses. SwiftLibreOOPWeb uses @tzachi-dar’s [LibreOOPAlgorithm](https://github.com/tzachi-dar/LibreOOPAlgorithm) running on an Android phone. 

SwiftLibreOOPWeb needs the following data as input:

* FRAM data of the Freestyle Libre sensor, i.e. header, body and footer bytes, as described in this wiki, and
* a state vector containing 24 bytes of data.

SwiftLibreOOPWeb then returns the following as output: 
* The current glucose value with corresponding error flag and minute counter,
* 32 sets of history data for the last eight hours, each with blood glucose value, error flag and minute counter, and
* a new state vector.

The state vector returned by the OOP algorithm is to be used as input state vector for the next set/reading of FRAM data. This provides some smoothing of otherwise sometimes „jumpy“ data. [citation needed -> @dabear?]

In order to investigate how specific features of the original Abbott algorithm work, only one parameter is changed with each test run. To achieve this, the FRAM data is manipulated such that the record of six bytes for one set of glucose data is used for each of the 32 history and each of the 16 trend data sets. That means the body part of the FRAM data is fully artificially constructed. In order to have valid FRAM, the CRC for the body, which resides in its first two bytes, has to be recalculated so that it matches the rest of the data. Otherwise (wrong crc) LibreOOP will return an error and no useful results. 

Contrary to the artificial body data, header and footer data are taken from an existing sensor. 

## Example   

The record of six bytes shall be 

	0x e8 03 c8 d4 5b 00

Thereof being `0xe803` the raw glucose value. Its decimal value can be calculated like this:

	0x e8 03 c8 d4 5b 00
       \   / 
        \ /  swap            mask with 0x3FFF            decimal
         +--------> 0x03e8 -------------------> 0x03e8 ----------> 1000
           
          

The remaining four bytes `0xc8d45b00` contain temperature related data and some possible flags and were taken from a reading of a normal sensor. 

Furthermore, data for header and footer is needed, which is also taken from some real sensor reading. The complete test input data then is in hex:

##### Header bytes 

    2d b7 c8 15 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 

##### Body bytes (with some comments)

    11 d6 08 10          -> crc and trend and history index
    e8 03 c8 d4 5b 00    -> record of six bytes of one trend glucose reading
    e8 03 c8 d4 5b 00    -> dito
    e8 03 c8 d4 5b 00    -> ...
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00    -> last record of trend glucose reading
    e8 03 c8 d4 5b 00    -> record of six bytes of one history glucose reading 
    e8 03 c8 d4 5b 00    -> dito
    e8 03 c8 d4 5b 00    -> ...
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00 
    e8 03 c8 d4 5b 00    -> last record of history glucose reading
    d9 11 00 00          -> minute counter and last two bytes which seem always zero


##### Footer bytes
    ad 71 00 00 da 03 a3 50 14 07 96 80 5a 00 ed a6 0a 81 1a e9 04 ae 2c 70 

##### Input state vector:
    ff ff 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ff ff 00 00 00 00 00 00 00 00 00 00 00 00 00 00 

This is the default value for an input state vector according to [SwiftLibreOOPWeb](https://github.com/dabear/SwiftLibreOOPWeb).

##### Libre OOP response

The response for the above data is

    currentBg: 90 FullAlgoResults: {
    "currenTrend":0,"currentBg":90.0,"currentTime":4568,
    "historicBg":[
    {"bg":90.0,"quality":0,"time":4095},    
    {"bg":90.0,"quality":0,"time":4110},
    {"bg":90.0,"quality":0,"time":4125},
    {"bg":90.0,"quality":0,"time":4140},
    {"bg":90.0,"quality":0,"time":4155},
    {"bg":90.0,"quality":0,"time":4170},
    {"bg":90.0,"quality":0,"time":4185},
    {"bg":90.0,"quality":0,"time":4200},
    {"bg":90.0,"quality":0,"time":4215},
    {"bg":90.0,"quality":0,"time":4230},
    {"bg":90.0,"quality":0,"time":4245},
    {"bg":90.0,"quality":0,"time":4260},
    {"bg":90.0,"quality":0,"time":4275},
    {"bg":90.0,"quality":0,"time":4290},
    {"bg":90.0,"quality":0,"time":4305},    
    {"bg":90.0,"quality":0,"time":4320},
    {"bg":90.0,"quality":0,"time":4335},
    {"bg":90.0,"quality":0,"time":4350},
    {"bg":90.0,"quality":0,"time":4365},
    {"bg":90.0,"quality":0,"time":4380},
    {"bg":90.0,"quality":0,"time":4395},
    {"bg":90.0,"quality":0,"time":4410},
    {"bg":90.0,"quality":0,"time":4425},
    {"bg":90.0,"quality":0,"time":4440},
    {"bg":90.0,"quality":0,"time":4455},
    {"bg":90.0,"quality":0,"time":4470},
    {"bg":90.0,"quality":0,"time":4485},
    {"bg":90.0,"quality":0,"time":4500},
    {"bg":90.0,"quality":0,"time":4515},
    {"bg":90.0,"quality":0,"time":4530},
    {"bg":90.0,"quality":0,"time":4545},
    {"bg":90.0,"quality":0,"time":4560}
    ]}

and as state vector: 

      d8 11 00 00 00 00 00 00 d8 b0 74 26 bd 82 56 40 d8 11 00 00 00 00 00 00 9a 35 f2 9f 19 5d 31 bd 

Obviously, LibreOOP returns the same blood glucose value of 90 (results are always rounded to full numbers), the same quality value of zero (this rather seems to be an error flag, which is zero for a "good" response) for the current blood glucose value and all 32 history blood glucose values. Time is the value of the minute counter of the respective blood glucose value. 

LibreOOP does not return trend blood glucose values but uses the trend (input) data to calculate a current glucose value. By providing a "flat" input of the same raw data over time, the response for the current blood glucose is flat, too. So this method neglects any possible extrapolation for e.g. rising trend data. Such effects could be studied in a separate investigation. It also neglects any effect of the state input vector, since the default input vector is always used for this study.

# Linearity of raw glucose values 

The first investigation is on whether the blood glucose values of the LibreOOP algorithm behave linear with respect to changes of the raw glucose values when the remaining bytes remain the same, i.e. for the same temperature and same other flag values. Therefore, the raw values [700, 1000, 1500, 2000, 2500, 3000] are used as input with the same remaining four bytes 0xC8D45B00 (as above) in each run. The table and the graph below show the input and the corresponding blood glucose values returned by LibreOOP. 


