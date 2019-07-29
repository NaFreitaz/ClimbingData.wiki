1 - Get all comp ids from the following URL (http://egw.ifsc-climbing.org/egw/ranking/json.php?type=ranking&cat=ICC_MB&cup=18_WC)
    Notice that the last part, (the 18_WC), needs to be "manually" updated.
    What we are looking for is the "route_names" part, which returns the following dictionary:
"route_names":{
"7128 ":"MeiringenWC\n13.04.2018",
"7134 ":"MoscowWC\n21.04.2018",
"7140 ":"ChongqingWC\n05.05.2018",
"7137 ":"TaianWC\n12.05.2018",
"7152 ":"TokyoWC\n02.06.2018",
"7158 ":"VailWC\n08.06.2018",
"7155 ":"MunichWC\n17.08.2018"
}

2 - Once we have the comp ID (the number above), then we need to plug them in the following URL(http://egw.ifsc-climbing.org/egw/ranking/json.php?comp=7134&cat=5&route=3)
    Keep in mind that the routes work as follows: 0 - qual A, 1 - qual B, 2 - Semis, 3 - Finals, -1 - General result
    As for the categories, they are the following: 1 - men lead, 2 - women lead, 5 - women bouldering, 6 - men bouldering, 23 - men speed, 24 - women speed
	