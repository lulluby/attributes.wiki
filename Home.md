   public class Solution
        {
            public int ClosedIsland(int[][] grid)
            {
                var n = grid.GetLength(0);
                var m = grid[0].GetLength(0);
                if (n < 3 || m < 3)
                {
                    return 0;
                }

                var res = 0;
                for (int i = 0; i < n; i++)
                {
                    if (grid[i][0] == 0)
                    {
                        fill(grid, i, 0);
                    }
                }
                for (int j = 0; j < m; j++)
                {
                    if (grid[0][j] == 0)
                    {
                        fill(grid, 0, j);
                    }
                }
                for (int p = 0; p < n; p++)
                {
                    for (int r = 0; r < m; r++)
                    {
                        if (grid[p][r] == 0)
                        {
                            fill(grid, p, r);
                            res++;
                        }
                    }
                }
                return res;
            }

            private void fill(int[][] grid, int i, int j)
            {
                if (grid[i][j] == 1)
                {
                    return;
                }
                grid[i][j] = 1;
                foreach (var v in GetAdj(grid, i, j))
                {
                    fill(grid, v[0], v[1]);
                }
            }

            private List<int[]> GetAdj(int[][] grid, int i, int j)
            {
                var n = grid.GetLength(0);
                var m = grid[0].GetLength(0);
                var result = new List<int[]>();
                for (int k = Math.Max(i - 1, i); k < Math.Min(i, n - 1); k++)
                {
                    for (int l = Math.Max(j - 1, j); l < Math.Min(j, m - 1); l++)
                    {
                        if (k != i || l != j)
                        {
                            result.Add(new int[2] { k, l });
                        }
                    }
                }
                return result;
            }
        }