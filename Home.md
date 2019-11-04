   private static int GetMaxLength(string[] strings)
        {
            var wordsLettersHashset = new HashSet<char>[strings.Length];
            var notInter = new HashSet<int>[strings.Length];
            var visited = new bool[strings.Length];
            int totalLength = 0;
            for (int i = 0; i < strings.Length; i++)
            {
                totalLength += strings[i].Length;
                wordsLettersHashset[i] = new HashSet<char>();
                notInter[i] = new HashSet<int>();
                foreach (var ch in strings[i])
                {
                    AddIfDoesntExist(wordsLettersHashset[i], ch);
                }
                for (int j = 0; j <= i; j++)
                {
                    foreach (var ch in strings[i])
                    {
                        if (!wordsLettersHashset[j].Contains(ch))
                        {
                            AddIfDoesntExist(notInter[j], i);
                            AddIfDoesntExist(notInter[i], j);
                        }
                        else
                        {
                            RemoveIfExists(notInter[j], i);
                            RemoveIfExists(notInter[i], j);
                            break;
                        }
                    }
                }
            }

            var m = 0;

            for (int i = 0; i < strings.Length; i++)
            {
                int sc = 0;
                var h = new HashSet<int>{};
                Dfs(i, h, sc, ref m);
                

                void Dfs(int current, HashSet<int> history, int sumc, ref int max)
                {
                    if (visited[current] || !history.All(notInter[current].Contains))
                    {
                        return;
                    }
                    sumc += strings[current].Length;
                    if (sumc > max)
                    {
                        max = sumc;
                    }
                    visited[current] = true;
                    history.Add(current);
                    foreach (var adj in notInter[current])
                    {
                        Dfs(adj, history, sumc, ref max);
                    }
                }
            }




            return m;
        }

        private static void AddIfDoesntExist(HashSet<char> hashSet, char ch)
        {
            if (!hashSet.Contains(ch))
            {
                hashSet.Add(ch);
            }
        }

        private static void RemoveIfExists(HashSet<int> hashSet, int i)
        {
            if (hashSet.Contains(i))
            {
                hashSet.Remove(i);
            }
        }

        private static void AddIfDoesntExist(HashSet<int> hashSet, int i)
        {
            if (!hashSet.Contains(i))
            {
                hashSet.Add(i);
            }
        }
