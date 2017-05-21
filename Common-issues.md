We suggest to override SignalR serializer settings in order to fix issues with non-unicode symbols randomly replaced by "��"
`            var serializer = new JsonSerializer();`
            `serializer.StringEscapeHandling = StringEscapeHandling.EscapeNonAscii;`

            `GlobalHost.DependencyResolver.Register(typeof(JsonSerializer), () => serializer);`