Hashtable hash = new Hashtable( );
hash.Add(2, "two");
hash.Add(1, "one");
hash.Add(3, "three");
ArrayList keys = new ArrayList(hash.Keys);
keys.Sort()
foreach (int key in keys)
{
    Console.WriteLine(hash[key]);
}