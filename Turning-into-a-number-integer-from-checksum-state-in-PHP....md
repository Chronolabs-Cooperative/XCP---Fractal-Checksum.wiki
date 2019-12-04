The following PHP will convert with the function '_**convertXCP2Int('abvscge33exw')**_' an XCP Checksum to a integer/double representative number

    <?php
    
    if (!function_exists("bcmod")) {
        function bcmod( $x, $y )
        {
            $take = 5;    
            $mod = '';
            do
            {
                $a = (int)$mod.substr( $x, 0, $take );
                $x = substr( $x, $take );
                $mod = $a % $y;   
            }
            while ( strlen($x) );
            return (int)$mod;
        }
    }
    
    if (!function_exists("convertXCP2Int")) {
        function convertXCP2Int($xcp = '', $modulus = 1234567890) {
            return bcmod(base_convert($xcp, 256, 10), $modulus);
        }
    }
    
    ?>