```
+       // !!!
+       restarted := false
+       cliContext.TestingKnobs.StoreTestingKnobs.TestingCommandFilter =
+               func(args storageutils.FilterArgs) *roachpb.Error {
+                       switch req := args.Req.(type) {
+                       case *roachpb.PutRequest:
+                               if bytes.Contains(req.Value.RawBytes, []byte("marker")) && !restarted {
+                                       log.Infof("!!! injecting retry error")
+                                       restarted = true
+                                       return roachpb.NewErrorWithTxn(
+                                               roachpb.NewTransactionRetryError(), args.Hdr.Txn)
+                               }
+                       }
+                       return nil
+               }
```