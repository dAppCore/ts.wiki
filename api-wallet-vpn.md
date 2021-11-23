  Usage:   `lthn daemon wallet vpn`
             

  Description:

    Wallet VPN RPC

  Options:

    -h, --help                         - Show this help.                                                
    --daemon-address         <string>  - Use daemon instance at :                           
    --daemon-host            <string>  - Use daemon instance at host  instead of localhost         
    --password               <string>  - Wallet password (escape/quote as needed)                       
    --password-file          <string>  - Wallet password file                                           
    --daemon-port            <string>  - Use daemon instance at port  instead of 48782             
    --daemon-login           <string>  - Specify username[:password] for daemon RPC client              
    --testnet                          - For testnet. Daemon must also be launched with --testnet flag  
    --restricted-rpc                   - Restricts to view-only commands                                
    --vpn-rpc-bind-port      <string>  - Sets bind port for VPN RPC server                              
    --trusted-daemon                   - Enable commands which rely on a trusted daemon                 
    --rpc-bind-ip            <string>  - Specify ip to bind rpc server                                  
    --rpc-login              <string>  - Specify username[:password] required for RPC server            
    --confirm-external-bind            - Confirm rpc-bind-ip value is NOT a loopback (local) IP         
    --wallet-file            <string>  - Use wallet                                                     
    --generate-from-json     <string>  - Generate wallet from JSON format file                          
    --log-file               <string>  - Specify log file                                               
    --log-level              <string>  - 0-4 or categories                                              
    --max-concurrency        <string>  - Max number of threads to use for a parallel job                
    --config-file            <string>  - Config file                                           