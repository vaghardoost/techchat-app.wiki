transfare data between any type of users should be encrypted and safe for that techchat have an encryption protocol and it's safe and secure

this protocol use for encrypte data AES-256-cbc Algorithm and use RSA (1024 bit) for transfare secret key.

if an user (client or service) connect to server need a shared key for encryption data first user generate a RSA public key and send to server. then server create a random key and a init vector (iv) and then encrypte by user public key and request back it.now user and server have shared secret key.

## security setup example
after generate RSA public key convert to **Base64** format and emit for `security-setup` listener

in java language:
```
KeyPairGenerator keyGenerator = KeyPairGenerator.getInstance("RSA");
keyGenerator.initialize(1024);
KeyPair keyPair = keyGenerator.generateKeyPair();
PublicKey publicKey = keyPair.getPublic();
String base64PublicKey = Base64.getEncoder().encodeToString(publicKey.getEncoded())
socket = IO.socket("http://103.215.221.139:912");// techchat ip server on 912 port number
socket.on(Socket.EVENT_CONNECT,(data)-> {
   socket.emit("security-setup",base64PublicKey);
});
```
after that server send a key and vector and should be decrype by RSA private key
```
socket.on("security-setup",(data)->{
      Cipher cipher = Cipher.getInstance("RSA/ECB/OAEPWithSHA1AndMGF1Padding");
      cipher.init(Cipher.DECRYPT_MODE,privateKey);
      byte[] byte_content = Base64.getDecoder().decode(data);
      String text = new String(cipher.doFinal(byte_content));
      JSONObject json = new JSONObject(text);
      json.getString("iv");//base64 format
      json.getString("key");//base64 format
});
```

after **security setup**, send and recieved message between users and server is secure but send and recieved between users have a diffrent. every request between users has a structure.if a service want to send a datapack to client thease message hav to part first body and secound certification.body is datapack encrypted and certification is keys of body and destination.may a datapack has more than one destination and this is for clients.

here explained about how protocol works step by step

## client to service
1. build a json "request" standard of service
2. generate "AES keys" for encryption message
3. encrypt "message" by "AES"(1nd index of array)
4. encrypt "AES keys" By Service Public Key(2nd index of array)discover by server
5. build message certification
6. encrypt message certification by AES for server(3nd index of array) in "security setup" generate key between server and client
7. emit Data to server (then server decrypt cert for redirect to service)

## service to client
1. build a "DataPack" standard of client when clients received data validation DataPack
2. generate "AES keys" for encryption DataPack
3. encrypt "DataPack" by "AES"(1nd index of array)
4. encrypt "AES keys" By "Client Public Key"(2nd index of array) discover by server
5. build "certification" of DataPack("optional" contain DataPack Secret Key)
6. encrypt certification by "AES" for Server(3nd index of array) in "security setup" generate key between server and client
7. emit Data To Server (then server decrypt certification for redirect to clients)

**example certification of service to client**

```
{
  "secret":{
    "key": "LY5z2FoSvXsjCVlUI71zTTyQt3blEmumXwmt5vEbMhk=",
    "iv": "CFhtz1Z3bvun+NYayov63g=="
  },
  "destination": {
    "clients": [1000016,1000032,1000064]
  }
}
```
