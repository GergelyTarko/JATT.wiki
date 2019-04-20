## Server
```c#
static void Main(string[] args)
{
    JATTServer server = new JATTServer();
    server.Port = 7991;
    server.UseAuth = true;
    server.UseEcho = true;
    server.EnableDiscovery = true;
    server.Password = "123";
    server.WelcomeMessage = "Test Server";
    server.OnClientConnected += Server_OnClientConnected;
    server.OnMessageReceived += Server_OnMessageReceived;
    server.OnClientDisconnected += Server_OnClientDisconnected;
    server.OnTransmissionEnd += Server_OnTransmissionEnd;
    server.OnClientRegistered += Server_OnClientRegistered;
	
	
    server.Start();
	
    Console.ReadLine();
	
    server.Stop();
}

private static void Server_OnClientRegistered(JATTServer.Connection client)
{
    Console.WriteLine("[Server]\t{0} registered", client.Identifier);
}

private static void Server_OnTransmissionEnd(JATTServer.Connection client, byte[] data)
{
    Console.WriteLine("[Server]\tTransmission end: {0}", Message.MessageEncoding.GetString(data));
}

private static void Server_OnClientDisconnected(JATTServer.Connection client)
{
    Console.WriteLine("[Server]\t{0} has disconnected", client.Identifier);
}

private static void Server_OnMessageReceived(JATTServer.Connection client, Message message)
{
    Console.WriteLine("[Server]\tReceived: {0} from: {1}", message.TextMessage, client.Identifier);
}

private static void Server_OnClientConnected(JATTServer.Connection client)
{
    Console.WriteLine("[Server]\tA client has connected");
}

```

## Client
```c#
static void Main(string[] args)
{
    JATTClient client = new JATTClient();
    client.UseEcho = true;
    client.OnConnected += Client_OnConnected;
    client.OnDisconnected += Client_OnDisconnected;
    client.OnMessageReceived += Client_OnMessageReceived;
    client.OnRegistered += Client_OnRegistered;
    client.OnRegisterFailed += Client_OnRegisterFailed;
    client.OnTransmissionEnd += Client_OnTransmissionEnd;
    client.OnWelcomeMsgReceived += Client_OnWelcomeMsgReceived;
    client.Identifier = "Client1";
    client.Password = "123";

                
    if (client.ConnectAndAuth("127.0.0.1", 7991))
    {
        client.SendMessage("Hello server!");
        client.Disconnect();
    }
}

private static void Client_OnWelcomeMsgReceived(ServerDetails serverDetails)
{
    Console.WriteLine("[Client]\tWelcome message received");
}

private static void Client_OnTransmissionEnd(byte[] data)
{
    Console.WriteLine("[Client]\tTransmission end: {0}" , Message.MessageEncoding.GetString(data));
}

private static void Client_OnRegisterFailed(string error)
{
    Console.WriteLine("[Client]\tRegister failed for reason: {0}" , error);
}

private static void Client_OnRegistered()
{
    Console.WriteLine("[Client]\tRegistered");
}

private static void Client_OnMessageReceived(Message message)
{
    Console.WriteLine("[Client]\tReceived: {0}", message.TextMessage);
}

private static void Client_OnDisconnected()
{
    Console.WriteLine("[Client]\tDisconnected");
}

private static void Client_OnConnected()
{
    Console.WriteLine("[Client]\tConnected");
}

```


Find servers on the network:
[Imgur](https://i.imgur.com/1JtOED3.gifv)