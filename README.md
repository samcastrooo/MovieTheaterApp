# MovieTheaterApp

dotnet new mvc -n MovieShowtimesApp

cd MovieShowtimesApp
using System;
using System.Collections.Generic;

namespace MovieShowtimesApp.Models
{
    public class Movie
    {
        public string Title { get; set; }
        public List<string> ShowTimes { get; set; }
    }

    public class MovieViewModel
    {
        public DateTime SelectedDate { get; set; }
        public List<Movie> Movies { get; set; }
    }
}
