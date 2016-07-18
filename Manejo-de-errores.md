            ''/////////////////////CAPA DATOS
            BEGIN TRY
                        ''Codigo
            END TRY
            BEGIN CATCH
                        SELECT 'ERROR'
            END CATCH
            
            
            ''////////////////////CAPA SERVICIO
            Try
                        ''Código
            Catch ex As Exception
            Dim dsError As New DataSet
            Dim dtError As New DataTable("TablaError")
            dtError.Columns.Add("tipoError", GetType(String))
            dtError.Columns.Add("Descripcion", GetType(String))
            dtError.Rows.Add(ex.InnerException.Message.ToString, ex.ToString)
            dsError.Tables.Add(dtError)
            Return dsError
Finally
                         LACONEXION.DisConnect()
            End Try
            
                        
                        
            ''/////////////////VALIDACIÓN CAPA CLIENTE
                                   dsReceptor = sd.RunService("servicioEjecutado", dsEnviado)

            If (dsReceptor.Tables.Contains("tablaError")) Then
                        MessageBox.Show(dsReceptor.Tables(0).Rows(0).Item(0).ToString + vbCrLf + dsReceptor.Tables(0).Rows(0).Item(1).ToString)
                                   Exit Sub
            End If

Agregado Finally y cierre de conexiones.
Agregaré el try catch a las servicios ya creados (por ahora no subiré nada), hay que agregar la validación en la capa usuario en donde se usen los servicios, hay que estipular dónde poner el try..catch, qué debería ir o no dentro y cuándo debería ir solamente un if de validación.
